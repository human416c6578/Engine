cmake_minimum_required(VERSION 3.22)
project(Engine)

# AUTO disables validation in Release and enables it in other configurations.
# Set ENGINE_VALIDATION_MODE=ON or OFF to override that behavior explicitly.
set(ENGINE_VALIDATION_MODE "AUTO" CACHE STRING
    "Vulkan validation layers: AUTO (OFF in Release), ON, or OFF")
set_property(CACHE ENGINE_VALIDATION_MODE PROPERTY STRINGS AUTO ON OFF)
string(TOUPPER "${ENGINE_VALIDATION_MODE}" ENGINE_VALIDATION_MODE_NORMALIZED)
if(NOT ENGINE_VALIDATION_MODE_NORMALIZED MATCHES "^(AUTO|ON|OFF)$")
    message(FATAL_ERROR
        "ENGINE_VALIDATION_MODE must be AUTO, ON, or OFF; got: ${ENGINE_VALIDATION_MODE}")
endif()

# Remove the old configure-time BOOL option. It persisted as ON after switching
# from Debug to Release, which kept validation enabled in the Release build.
if(DEFINED CACHE{ENGINE_ENABLE_VALIDATION})
    unset(ENGINE_ENABLE_VALIDATION CACHE)
    message(STATUS "Removed obsolete ENGINE_ENABLE_VALIDATION cache option; use ENGINE_VALIDATION_MODE")
endif()

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)


# Find the installed Vulkan SDK.
find_package(Vulkan REQUIRED)


find_package(Threads REQUIRED)
if(WIN32)
    include(cmake/WindowsDependencies.cmake)
else()
    find_package(glfw3 CONFIG REQUIRED)
    find_package(assimp CONFIG REQUIRED)
endif()


# imgui + imgui_filedialog sources
file(GLOB IMGUI_SOURCES
    ${PROJECT_SOURCE_DIR}/include/third_party/imgui/*.cpp
    ${PROJECT_SOURCE_DIR}/include/third_party/imgui_filedialog/*.cpp
)


# Engine sources
file(GLOB_RECURSE ENGINE_SOURCES CONFIGURE_DEPENDS
    ${PROJECT_SOURCE_DIR}/src/*.cpp
)


# Executable
add_executable(EngineApp
    ${ENGINE_SOURCES}
    ${IMGUI_SOURCES}
)
# Keep engine/vendor include paths out of the Assimp source build.
target_include_directories(EngineApp PRIVATE
    ${PROJECT_SOURCE_DIR}/include
    ${PROJECT_SOURCE_DIR}/include/third_party
)

if(ENGINE_VALIDATION_MODE_NORMALIZED STREQUAL "AUTO")
    target_compile_definitions(EngineApp PRIVATE
        ENGINE_ENABLE_VALIDATION=$<IF:$<CONFIG:Release>,0,1>)
elseif(ENGINE_VALIDATION_MODE_NORMALIZED STREQUAL "ON")
    target_compile_definitions(EngineApp PRIVATE ENGINE_ENABLE_VALIDATION=1)
else()
    target_compile_definitions(EngineApp PRIVATE ENGINE_ENABLE_VALIDATION=0)
endif()

# GLSL → SPIR-V compilation
set(SHADER_DIR ${PROJECT_SOURCE_DIR}/shaders)
set(SHADER_OUTPUT_DIR ${PROJECT_SOURCE_DIR}/shaders)

file(GLOB SHADER_SOURCES
    ${SHADER_DIR}/*.vert
    ${SHADER_DIR}/*.frag
    ${SHADER_DIR}/*.comp
)

find_program(GLSLC glslc HINTS
    $ENV{VULKAN_SDK}/Bin
    $ENV{VULKAN_SDK}/bin
)

if(NOT GLSLC)
  message(FATAL_ERROR "glslc not found — install Vulkan SDK")
endif()

foreach(SHADER ${SHADER_SOURCES})
  get_filename_component(FILE_NAME ${SHADER} NAME_WE)
  set(SPIRV ${SHADER_OUTPUT_DIR}/${FILE_NAME}.spv)

  add_custom_command(
        OUTPUT ${SPIRV}
        COMMAND ${CMAKE_COMMAND} -E make_directory ${SHADER_OUTPUT_DIR}
        COMMAND ${GLSLC} ${SHADER} -o ${SPIRV}
        DEPENDS ${SHADER}
        COMMENT "Compiling shader: ${FILE_NAME}"
    )

  list(APPEND SPIRV_BINARIES ${SPIRV})
endforeach()

# Create custom target so shaders always build
add_custom_target(Shaders ALL DEPENDS ${SPIRV_BINARIES})

# Ensure Engine builds shaders first
add_dependencies(EngineApp Shaders)

# Prefer the linked Assimp build's headers over old bundled copies. Its paths
# must come before GLFW's bundled third-party include root on Windows.
set_property(TARGET EngineApp PROPERTY NO_SYSTEM_FROM_IMPORTED TRUE)
target_include_directories(EngineApp BEFORE PRIVATE
    $<TARGET_PROPERTY:assimp::assimp,INTERFACE_INCLUDE_DIRECTORIES>
    $<TARGET_PROPERTY:glfw,INTERFACE_INCLUDE_DIRECTORIES>
)

target_link_libraries(EngineApp PRIVATE
    Vulkan::Vulkan
    glfw
    assimp::assimp
    Threads::Threads
    ${CMAKE_DL_LIBS}
)

# Keep warnings visible, but do not make existing third-party warnings fatal.
if(MSVC)
  target_compile_options(EngineApp PRIVATE /W4 /utf-8)
endif()
if(WIN32)
  target_compile_definitions(EngineApp PRIVATE NOMINMAX WIN32_LEAN_AND_MEAN)
endif()
if(NOT MSVC)
  target_compile_options(EngineApp PRIVATE -Wall -Wextra -Wpedantic -Wno-unused-parameter)
endif()

# A minimal runnable physics-demo folder; launch with this folder as cwd.
# Asset-only changes must be copied even when the executable does not relink.
option(ENGINE_STAGE_RUNTIME_FILES "Copy shaders and minimal demo assets beside EngineApp" ON)
if(ENGINE_STAGE_RUNTIME_FILES)
  set(ENGINE_RUNTIME_ASSETS
      assets/hdr/rostock_laage_airport_2k.hdr
      assets/textures/dummy.jpg
      assets/scenes/physics_demo.json
  )
  add_custom_target(EngineRuntimeFiles ALL
      COMMAND ${CMAKE_COMMAND} -E make_directory "$<TARGET_FILE_DIR:EngineApp>/shaders"
      COMMAND ${CMAKE_COMMAND} -E copy_if_different
          ${SPIRV_BINARIES} "$<TARGET_FILE_DIR:EngineApp>/shaders"
      DEPENDS ${SPIRV_BINARIES}
      VERBATIM
  )
  add_dependencies(EngineRuntimeFiles Shaders)
  foreach(ASSET IN LISTS ENGINE_RUNTIME_ASSETS)
    if(NOT EXISTS "${PROJECT_SOURCE_DIR}/${ASSET}")
      message(FATAL_ERROR "Required runtime asset is missing: ${ASSET}")
    endif()
    get_filename_component(ASSET_DIRECTORY "${ASSET}" DIRECTORY)
    add_custom_command(TARGET EngineRuntimeFiles POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E make_directory "$<TARGET_FILE_DIR:EngineApp>/${ASSET_DIRECTORY}"
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
            "${PROJECT_SOURCE_DIR}/${ASSET}" "$<TARGET_FILE_DIR:EngineApp>/${ASSET}"
        VERBATIM
    )
  endforeach()
  add_dependencies(EngineApp EngineRuntimeFiles)
endif()

if(WIN32)
  # Empty for static dependencies. Imported shared targets must expose their
  # runtime locations for TARGET_RUNTIME_DLLS to discover them.
  add_custom_command(TARGET EngineApp POST_BUILD
      COMMAND ${CMAKE_COMMAND}
          "-DDLLS=$<TARGET_RUNTIME_DLLS:EngineApp>"
          "-DDESTINATION=$<TARGET_FILE_DIR:EngineApp>"
          -P "${PROJECT_SOURCE_DIR}/cmake/CopyRuntimeDlls.cmake"
      VERBATIM
  )
  set_property(TARGET EngineApp PROPERTY VS_DEBUGGER_WORKING_DIRECTORY "$<TARGET_FILE_DIR:EngineApp>")
endif()

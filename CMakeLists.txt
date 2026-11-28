
# ==============================================================================
# RenewDtBlkFx
# Cross-platform JUCE audio plugin
#
# Formats:
#   - VST3 (JUCE native)
#   - CLAP (clap-juce-extensions)
#
# Platforms:
#   - Windows (MSVC)
#   - macOS (Apple Clang)
#
# Dependencies:
#   - JUCE (Git submodule)
#   - clap-juce-extensions (Git submodule)
#   - FFTW3f (vcpkg)
#
# Build system: CMake >= 3.22
# C++ standard: C++17
# ==============================================================================

cmake_minimum_required(VERSION 3.22)

project(DTBLKFX
    VERSION 2.0.0
    DESCRIPTION "RenewDtBlkFx audio plugin"
    LANGUAGES C CXX
)

# ==============================================================================
# Build configuration
# ==============================================================================

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Position-independent code is required by some plugin build configurations.
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

# Diagnostic applications are separate from automated CTest tests.
option(DTBLKFX_BUILD_DIAGNOSTICS
    "Build DSP diagnostic and comparison applications"
    OFF
)

# ==============================================================================
# Dependency locations
# ==============================================================================

set(JUCE_DIR
    "${CMAKE_CURRENT_SOURCE_DIR}/modules/juce"
)

set(CLAP_JUCE_EXTENSIONS_DIR
    "${CMAKE_CURRENT_SOURCE_DIR}/modules/clap-juce-extensions"
)

# Check that Git submodules have been initialized.

if(NOT EXISTS "${JUCE_DIR}/CMakeLists.txt")
    message(FATAL_ERROR
        "JUCE not found. Initialize Git submodules:\n"
        "git submodule update --init --recursive"
    )
endif()

if(NOT EXISTS "${CLAP_JUCE_EXTENSIONS_DIR}/CMakeLists.txt")
    message(FATAL_ERROR
        "clap-juce-extensions not found.\n"
        "Initialize Git submodules:\n"
        "git submodule update --init --recursive"
    )
endif()

# ==============================================================================
# JUCE
# ==============================================================================

add_subdirectory(
    "${JUCE_DIR}"
    "${CMAKE_BINARY_DIR}/JUCE"
)

# ==============================================================================
# CLAP JUCE Extensions
# ==============================================================================

add_subdirectory(
    "${CLAP_JUCE_EXTENSIONS_DIR}"
    "${CMAKE_BINARY_DIR}/clap-juce-extensions"
    EXCLUDE_FROM_ALL
)

# ==============================================================================
# External dependencies
# ==============================================================================

# FFTW3f: single-precision FFTW API used by the DSP engine.
find_package(FFTW3f CONFIG REQUIRED)

# ==============================================================================
# Legacy DSP engine foundation
# ==============================================================================

add_library(DtBlkFxEngine STATIC
    src/DtBlkFxEngine.cpp
    src/DtBlkFxSweepTables.cpp
)

target_include_directories(DtBlkFxEngine PUBLIC
    "${CMAKE_CURRENT_SOURCE_DIR}/src"
)

target_compile_features(DtBlkFxEngine PUBLIC cxx_std_17)
target_link_libraries(DtBlkFxEngine PUBLIC FFTW3::fftw3f)

# ==============================================================================
# Automated tests
# ==============================================================================

include(CTest)

if(BUILD_TESTING)

    add_executable(DtBlkFxEngineTests
        tests/DtBlkFxEngineTests.cpp
    )
    target_link_libraries(DtBlkFxEngineTests PRIVATE DtBlkFxEngine)
    add_test(NAME DtBlkFxEngineTests COMMAND DtBlkFxEngineTests)

    # Robustness tests: all effects, FFT sizes, sample rates, block sizes,
    # reset behavior and API misuse.
    add_executable(DtBlkFxRobustnessTests
        tests/DtBlkFxRobustnessTests.cpp
    )
    target_link_libraries(DtBlkFxRobustnessTests PRIVATE DtBlkFxEngine)
    add_test(NAME DtBlkFxRobustnessTests COMMAND DtBlkFxRobustnessTests)
    set_tests_properties(DtBlkFxRobustnessTests PROPERTIES TIMEOUT 900)

    # Parameter tests: hostile values, automation storms, extreme tempo,
    # FFT and delay sweeps.
    add_executable(DtBlkFxParameterTests
        tests/DtBlkFxParameterTests.cpp
    )
    target_link_libraries(DtBlkFxParameterTests PRIVATE DtBlkFxEngine)
    add_test(NAME DtBlkFxParameterTests COMMAND DtBlkFxParameterTests)
    set_tests_properties(DtBlkFxParameterTests PROPERTIES TIMEOUT 900)

    # Host timing tests: tempo and beat-grid tracking, block-sync alignment.
    add_executable(DtBlkFxHostTimingTests
        tests/DtBlkFxHostTimingTests.cpp
    )
    target_link_libraries(DtBlkFxHostTimingTests PRIVATE DtBlkFxEngine)
    add_test(NAME DtBlkFxHostTimingTests COMMAND DtBlkFxHostTimingTests)
    set_tests_properties(DtBlkFxHostTimingTests PROPERTIES TIMEOUT 600)

    # Fixed latency tests: delay independence from FFT size and safe FFT
    # size changes during playback.
    add_executable(DtBlkFxFixedLatencyTests
        tests/DtBlkFxFixedLatencyTests.cpp
    )
    target_link_libraries(DtBlkFxFixedLatencyTests PRIVATE DtBlkFxEngine)
    add_test(NAME DtBlkFxFixedLatencyTests COMMAND DtBlkFxFixedLatencyTests)
    set_tests_properties(DtBlkFxFixedLatencyTests PROPERTIES TIMEOUT 900)

endif()

# ==============================================================================
# DSP diagnostic applications
# ==============================================================================

if(DTBLKFX_BUILD_DIAGNOSTICS)

    # Diagnostic: measures delay of the new engine and legacy VST2 plugin.
    add_executable(DtBlkFxFftSwitchDiagnostic
        tests/diagnostics/DtBlkFxFftSwitchDiagnostic.cpp
    )
    target_link_libraries(DtBlkFxFftSwitchDiagnostic PRIVATE DtBlkFxEngine)

    # Comparison: renders identical audio through legacy and new engines.
    add_executable(DtBlkFxEffectComparison
        tests/diagnostics/DtBlkFxEffectComparison.cpp
    )
    target_link_libraries(DtBlkFxEffectComparison PRIVATE DtBlkFxEngine)

    # Probe: compares one effect and optionally writes WAV files.
    add_executable(DtBlkFxEffectProbe
        tests/diagnostics/DtBlkFxEffectProbe.cpp
    )
    target_link_libraries(DtBlkFxEffectProbe PRIVATE DtBlkFxEngine)

endif()

# ==============================================================================
# Plugin definition
# ==============================================================================

juce_add_plugin(DtBlkFx

    # Plugin identity
    COMPANY_NAME "Tapester"
    COMPANY_WEBSITE "https://github.com/tapester/RenewDtBlkFx"
    PRODUCT_NAME "RenewDtBlkFx"
    DESCRIPTION "Frequency-domain audio effects processor"

    # Keep these codes stable once the plugin is released.
    PLUGIN_MANUFACTURER_CODE Tpst
    PLUGIN_CODE RnDt

    # Native JUCE plugin formats.
    # CLAP is added separately below.
    FORMATS VST3

    # Plugin characteristics
    IS_SYNTH FALSE
    NEEDS_MIDI_INPUT FALSE
    NEEDS_MIDI_OUTPUT FALSE
    IS_MIDI_EFFECT FALSE

    # VST3 category
    VST3_CATEGORIES Fx Filter Pitch Shift

    # Avoid modifying a developer's plugin installation.
    COPY_PLUGIN_AFTER_BUILD FALSE

    # Add version information to the plugin binary.
    VERSION ${PROJECT_VERSION}
)

# ==============================================================================
# CLAP plugin definition
# ==============================================================================

clap_juce_extensions_plugin(
    TARGET DtBlkFx

    CLAP_ID "com.tapester.renewdtblkfx"
    CLAP_FEATURES audio-effect filter frequency-shifter glitch
)

# Stage the FFTW runtime for the dynamic Windows triplet.
if(WIN32 AND VCPKG_TARGET_TRIPLET STREQUAL "x64-windows")
    foreach(plugin_target IN ITEMS DtBlkFx_VST3 DtBlkFx_CLAP)
        add_custom_command(TARGET ${plugin_target} POST_BUILD
            COMMAND ${CMAKE_COMMAND} -E copy_if_different
                "$<TARGET_FILE:FFTW3::fftw3f>"
                "$<TARGET_FILE_DIR:${plugin_target}>"
            COMMENT "Staging FFTW runtime for ${plugin_target}"
            VERBATIM
        )
    endforeach()
endif()

# ==============================================================================
# Plugin source files
# ==============================================================================

# Shown on the splash picture.
target_compile_definitions(DtBlkFx PUBLIC DTBLKFX_VERSION="${PROJECT_VERSION}")

target_sources(DtBlkFx PRIVATE
    src/DtBlkFxEditor.cpp
    src/DtBlkFxWidgets.cpp
    src/DtBlkFxProcessor.cpp
)

# The original plug-in's pictures, compiled into the editor.
juce_add_binary_data(DtBlkFxImages SOURCES
    resources/stereo_fx_bg.png
    resources/stereo_global_ctrl.png
    resources/stereo_hslider_bg_coarse.png
    resources/stereo_hslider_bg_fine.png
    resources/stereo_hslider_knob_coarse.png
    resources/stereo_hslider_knob_fine.png
    resources/stereo_splash.png
)
set_target_properties(DtBlkFxImages PROPERTIES POSITION_INDEPENDENT_CODE TRUE)

# ==============================================================================
# JUCE compile definitions
# ==============================================================================

target_compile_definitions(DtBlkFx PUBLIC
    JUCE_REPORT_APP_USAGE=0
    JUCE_WEB_BROWSER=0
    JUCE_USE_CURL=0
    JUCE_VST3_CAN_REPLACE_VST2=0
)

# ==============================================================================
# Compiler and platform configuration
# ==============================================================================

target_compile_features(DtBlkFx PRIVATE cxx_std_17)

target_link_libraries(DtBlkFx PRIVATE
    juce::juce_audio_utils
    juce::juce_recommended_config_flags
    juce::juce_recommended_warning_flags
    juce::juce_recommended_lto_flags
    DtBlkFxEngine
    DtBlkFxImages
)

# ==============================================================================
# JUCE-linked tests
# These compile the real processor, independently of plugin packaging.
# ==============================================================================

if(BUILD_TESTING)

    foreach(juce_test_name IN ITEMS
        DtBlkFxProcessorTests
        DtBlkFxStateTests
        DtBlkFxHostTests
    )

        juce_add_console_app(${juce_test_name}
            PRODUCT_NAME "${juce_test_name}"
        )

        target_sources(${juce_test_name} PRIVATE
            tests/${juce_test_name}.cpp
            src/DtBlkFxProcessor.cpp
            src/DtBlkFxEditor.cpp
            src/DtBlkFxWidgets.cpp
        )

        target_compile_definitions(${juce_test_name} PRIVATE
            DTBLKFX_VERSION="${PROJECT_VERSION}")

        target_include_directories(${juce_test_name} PRIVATE
            "${CMAKE_CURRENT_SOURCE_DIR}/src"
        )

        target_compile_definitions(${juce_test_name} PRIVATE
            "JucePlugin_Name=\"DtBlkFx\""
            JucePlugin_IsMidiEffect=0
            JucePlugin_IsSynth=0
            JucePlugin_WantsMidiInput=0
            JucePlugin_ProducesMidiOutput=0
            JUCE_WEB_BROWSER=0
            JUCE_USE_CURL=0
        )

        target_link_libraries(${juce_test_name} PRIVATE
            juce::juce_audio_utils
            juce::juce_recommended_config_flags
            juce::juce_recommended_warning_flags
            DtBlkFxEngine
            DtBlkFxImages
        )

        add_test(NAME ${juce_test_name} COMMAND ${juce_test_name})
        set_tests_properties(${juce_test_name} PROPERTIES TIMEOUT 600)

    endforeach()

endif()

# ==============================================================================
# Build information
# ==============================================================================

message(STATUS "========================================")
message(STATUS "RenewDtBlkFx configuration")
message(STATUS "========================================")
message(STATUS "Version:          ${PROJECT_VERSION}")
message(STATUS "C++ standard:     ${CMAKE_CXX_STANDARD}")
message(STATUS "Build type:       ${CMAKE_BUILD_TYPE}")
message(STATUS "System:           ${CMAKE_SYSTEM_NAME}")
message(STATUS "Processor:        ${CMAKE_SYSTEM_PROCESSOR}")
message(STATUS "OSX architecture: ${CMAKE_OSX_ARCHITECTURES}")
message(STATUS "Deployment target:${CMAKE_OSX_DEPLOYMENT_TARGET}")
message(STATUS "vcpkg triplet:    ${VCPKG_TARGET_TRIPLET}")
message(STATUS "VST3:             Enabled")
message(STATUS "CLAP:             Enabled")
message(STATUS "FFTW3f:           Required")
message(STATUS "Testing:          ${BUILD_TESTING}")
message(STATUS "Diagnostics:      ${DTBLKFX_BUILD_DIAGNOSTICS}")
message(STATUS "========================================")

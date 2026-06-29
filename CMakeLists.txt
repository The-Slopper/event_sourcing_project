# Event Sourcing - (c) 2026 Example Org - MIT License
# Author: Engineering Team <engineering@example.com>
cmake_minimum_required(VERSION 3.27)
project(event_sourcing_project
        VERSION 1.0.0
        DESCRIPTION "Service baseado in event sourcing with eventos immutable and projecoes."
        HOMEPAGE_URL "https://git.example.com/event-sourcing-project"
        LANGUAGES C)

set(CMAKE_C_STANDARD 17)
include_directories(include)

file(GLOB SOURCES src/*.c)
add_executable(app ${SOURCES})

enable_testing()
add_test(NAME unit COMMAND app)

cmake_minimum_required(VERSION 3.10)
project(aggregator VERSION 0.1 DESCRIPTION "basic tools to manage sample streams")
find_package(Rock)
set(CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH} "${CMAKE_SOURCE_DIR}/cmake")

rock_init()
rock_standard_layout()


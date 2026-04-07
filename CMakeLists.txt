cmake_minimum_required(VERSION 4.2)
project(ExercicioListaEncadeada)

set(CMAKE_CXX_STANDARD 20)

add_executable(ExercicioListaEncadeada main.cpp)

# Custom "run" target so you can build+run with a single command:
#   cmake --build <build-dir> --target run
# It will ensure the executable is built and then execute it from the project root.
add_custom_target(run
	DEPENDS ExercicioListaEncadeada
	COMMAND $<TARGET_FILE:ExercicioListaEncadeada>
	WORKING_DIRECTORY ${CMAKE_PROJECT_DIR}
)


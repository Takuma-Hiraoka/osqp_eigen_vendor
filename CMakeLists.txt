cmake_minimum_required(VERSION 3.16)
project(osqp_eigen)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(ament_cmake REQUIRED)
find_package(Eigen3 3.3 REQUIRED)

include(ExternalProject)

set(OSQP_VERSION "v0.6.3")
set(OSQP_EIGEN_VERSION "v0.8.1")
set(OSQP_EIGEN_INSTALL_DIR "${CMAKE_INSTALL_PREFIX}")

ExternalProject_Add(osqp_external
  GIT_REPOSITORY https://github.com/osqp/osqp.git
  GIT_TAG ${OSQP_VERSION}
  CMAKE_ARGS
    -DCMAKE_INSTALL_PREFIX=${OSQP_EIGEN_INSTALL_DIR}
    -DCMAKE_BUILD_TYPE=Release
    -DBUILD_SHARED_LIBS=ON
)

ExternalProject_Add(osqp_eigen_external
  GIT_REPOSITORY https://github.com/gbionics/osqp-eigen.git
  GIT_TAG ${OSQP_EIGEN_VERSION}
  DEPENDS osqp_external
  CMAKE_ARGS
    -DCMAKE_INSTALL_PREFIX=${OSQP_EIGEN_INSTALL_DIR}
    -DCMAKE_PREFIX_PATH=${OSQP_EIGEN_INSTALL_DIR}
    -DCMAKE_BUILD_TYPE=Release
    -DBUILD_TESTING=OFF
)

add_library(${PROJECT_NAME} INTERFACE)
add_dependencies(${PROJECT_NAME} osqp_eigen_external)

target_include_directories(${PROJECT_NAME} INTERFACE
  $<BUILD_INTERFACE:${OSQP_EIGEN_INSTALL_DIR}/include>
  $<BUILD_INTERFACE:${OSQP_EIGEN_INSTALL_DIR}/include/osqp>
  $<INSTALL_INTERFACE:include>
  $<INSTALL_INTERFACE:include/osqp>
)

target_link_libraries(${PROJECT_NAME} INTERFACE
  Eigen3::Eigen
  $<BUILD_INTERFACE:${OSQP_EIGEN_INSTALL_DIR}/lib/libOsqpEigen.so>
  $<BUILD_INTERFACE:${OSQP_EIGEN_INSTALL_DIR}/lib/libosqp.so>
  $<INSTALL_INTERFACE:${OSQP_EIGEN_INSTALL_DIR}/lib/libOsqpEigen.so>
  $<INSTALL_INTERFACE:${OSQP_EIGEN_INSTALL_DIR}/lib/libosqp.so>
)

install(TARGETS ${PROJECT_NAME}
  EXPORT export_${PROJECT_NAME}
)

ament_export_targets(export_${PROJECT_NAME} HAS_LIBRARY_TARGET)
ament_export_dependencies(Eigen3)
ament_export_include_directories(include include/osqp)

ament_package()

cmake_minimum_required(VERSION 3.7)

project(SLAM3D_DB VERSION "1.0.0")
enable_testing()

include(slam3d_db-dependencies.cmake)
add_subdirectory(slam3d)

set(CMAKE_DESTINATION lib/cmake/slam3d_db)

# Export the library interface (only if an optional backend was actually built)
get_property(SLAM3D_DB_HAS_EXPORTED_TARGETS GLOBAL PROPERTY SLAM3D_DB_HAS_EXPORTED_TARGETS)
if(SLAM3D_DB_HAS_EXPORTED_TARGETS)
	install(EXPORT slam3d_db-targets
		NAMESPACE slam3d_db::
		DESTINATION ${CMAKE_DESTINATION}
	)
endif()

# Create and install the version file
include(CMakePackageConfigHelpers)
write_basic_package_version_file("slam3d_db-config-version.cmake"
	VERSION ${SLAM3D_DB_VERSION}
	COMPATIBILITY SameMajorVersion
)

if(SLAM3D_DB_HAS_EXPORTED_TARGETS)
install(
	FILES slam3d_db-config.cmake
	DESTINATION ${CMAKE_DESTINATION})
else()
install(
	FILES slam3d_db_no_target-config.cmake
	RENAME slam3d_db-config.cmake
	DESTINATION ${CMAKE_DESTINATION})
endif()

install(
	FILES
		slam3d_db-dependencies.cmake
		${PROJECT_BINARY_DIR}/slam3d_db-config-version.cmake
	DESTINATION
		${CMAKE_DESTINATION}
)

# Install catkin package-manifest
install(
	FILES package.xml
	DESTINATION share/slam3d_db
)

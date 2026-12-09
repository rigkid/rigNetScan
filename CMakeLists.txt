file(READ "${CMAKE_CURRENT_LIST_DIR}/pack.json" PACK_JSON)
string(JSON PACK_NAME GET "${PACK_JSON}" name)

add_library(${PACK_NAME} STATIC
	src/rigNetScan.cpp
	src/rigNetScan.h
	src/NetIo.cpp
	src/NetIo.h
	src/CNetScan.h
	src/CNetHost.h
)
target_link_libraries(${PACK_NAME} PUBLIC rigkit)
if(WIN32)
	target_link_libraries(${PACK_NAME} PRIVATE ws2_32 iphlpapi)
endif()
target_include_directories(${PACK_NAME} PUBLIC
	$<BUILD_INTERFACE:${CMAKE_CURRENT_LIST_DIR}/src>
)

# Optional UI hook: compile and link IpScannerWindow only when the app manifest
# loads rigImGui (deferred so manifest order cannot drop it, and headless apps
# do not accidentally pull rigImGui in).
function(_rigNetScan_link_optional_leaves)
	if(TARGET rigImGui)
		get_target_property(_dir rigNetScan SOURCE_DIR)
		target_sources(rigNetScan PRIVATE
			"${_dir}/src/IpScannerWindow.cpp"
			"${_dir}/src/IpScannerWindow.h"
		)
		target_link_libraries(rigNetScan PUBLIC rigImGui)
		# Handle2D in rigImGui calls PrimitiveBounds in rigComponent; GNU ld needs
		# the provider after the requester.
		if(TARGET rigComponent)
			target_link_libraries(rigNetScan PRIVATE rigComponent)
		endif()
	endif()
endfunction()
cmake_language(DEFER DIRECTORY "${CMAKE_SOURCE_DIR}" CALL _rigNetScan_link_optional_leaves)
message(STATUS "Configured pack: ${PACK_NAME} (LAN TCP scan)")

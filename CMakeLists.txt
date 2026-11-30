cmake_minimum_required(VERSION 3.21)

project(DataStructuresAndAlgorithms LANGUAGES C)

# Enforce C23 standard across all targets
set(CMAKE_C_STANDARD 23)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Always place compiled artifacts under <repo_root>/.build/
set(PROJECT_BUILD_ROOT "${CMAKE_SOURCE_DIR}/.build")

if(CMAKE_BINARY_DIR STREQUAL "${PROJECT_BUILD_ROOT}")
	message(FATAL_ERROR "Do not use .build as the CMake build directory. Configure with: cmake -S . -B .cmake")
endif()

function(dsa_set_output_dir target_name output_dir)
	set_target_properties(${target_name} PROPERTIES
		RUNTIME_OUTPUT_DIRECTORY "${output_dir}"
		LIBRARY_OUTPUT_DIRECTORY "${output_dir}"
		ARCHIVE_OUTPUT_DIRECTORY "${output_dir}"
	)

	# Also override per-config output dirs so multi-config generators
	# (e.g. Visual Studio, Ninja Multi-Config) do not append /Debug or /Release.
	foreach(config IN LISTS CMAKE_CONFIGURATION_TYPES)
		string(TOUPPER "${config}" config_upper)
		set_target_properties(${target_name} PROPERTIES
			"RUNTIME_OUTPUT_DIRECTORY_${config_upper}" "${output_dir}"
			"LIBRARY_OUTPUT_DIRECTORY_${config_upper}" "${output_dir}"
			"ARCHIVE_OUTPUT_DIRECTORY_${config_upper}" "${output_dir}"
		)
	endforeach()
endfunction()

function(dsa_make_unique_target_name raw_name out_var)
	string(REPLACE "/" "__" sanitized "${raw_name}")
	string(REPLACE "\\" "__" sanitized "${sanitized}")
	string(REGEX REPLACE "[^A-Za-z0-9_.-]" "_" sanitized "${sanitized}")

	if(TARGET "${sanitized}")
		string(MD5 name_hash "${raw_name}")
		string(SUBSTRING "${name_hash}" 0 8 short_hash)
		set(sanitized "${sanitized}_${short_hash}")
	endif()

	set(${out_var} "${sanitized}" PARENT_SCOPE)
endfunction()

function(dsa_file_defines_main file_path out_var)
	file(READ "${file_path}" file_content)
	# Strip single-line comments to avoid false positives
	string(REGEX REPLACE "//[^\n]*" "" stripped_content "${file_content}")

	if(stripped_content MATCHES "(^|[;{}\r\n])[ \t]*(int|void)[ \t\r\n]+main[ \t\r\n]*\\(")
		set(${out_var} TRUE PARENT_SCOPE)
	else()
		set(${out_var} FALSE PARENT_SCOPE)
	endif()
endfunction()

function(dsa_register_category category_name)
	set(category_dir "${CMAKE_SOURCE_DIR}/${category_name}")
	if(NOT EXISTS "${category_dir}")
		return()
	endif()

	file(GLOB_RECURSE all_c_files CONFIGURE_DEPENDS "${category_dir}/*.c")
	if(NOT all_c_files)
		return()
	endif()

	# Collect unique directories containing .c files
	set(source_dirs "")
	foreach(c_file IN LISTS all_c_files)
		get_filename_component(src_dir "${c_file}" DIRECTORY)
		list(APPEND source_dirs "${src_dir}")
	endforeach()
	list(REMOVE_DUPLICATES source_dirs)

	foreach(src_dir IN LISTS source_dirs)
		file(RELATIVE_PATH rel_dir "${category_dir}" "${src_dir}")
		if(rel_dir STREQUAL "." OR rel_dir STREQUAL "")
			set(output_dir "${PROJECT_BUILD_ROOT}/${category_name}")
			set(rel_label "root")
		else()
			set(output_dir "${PROJECT_BUILD_ROOT}/${category_name}/${rel_dir}")
			set(rel_label "${rel_dir}")
		endif()

		file(GLOB dir_c_files CONFIGURE_DEPENDS "${src_dir}/*.c")

		set(entry_files "")
		set(support_files "")
		foreach(c_file IN LISTS dir_c_files)
			dsa_file_defines_main("${c_file}" has_main)
			if(has_main)
				list(APPEND entry_files "${c_file}")
			else()
				list(APPEND support_files "${c_file}")
			endif()
		endforeach()

		if(entry_files)
			foreach(entry_file IN LISTS entry_files)
				get_filename_component(file_stem "${entry_file}" NAME_WE)
				dsa_make_unique_target_name("${category_name}__${rel_label}__${file_stem}" target_name)

				add_executable(${target_name} "${entry_file}" ${support_files})
				set_target_properties(${target_name} PROPERTIES
					OUTPUT_NAME "${file_stem}"
					C_STANDARD 23
					C_STANDARD_REQUIRED ON
					C_EXTENSIONS OFF
				)
				target_include_directories(${target_name} PRIVATE
					"${src_dir}"
					"${CMAKE_SOURCE_DIR}/Data Structures"
					"${CMAKE_SOURCE_DIR}/Algorithms"
				)
				dsa_set_output_dir(${target_name} "${output_dir}")
			endforeach()
		elseif(support_files)
			get_filename_component(dir_name "${src_dir}" NAME)
			dsa_make_unique_target_name("${category_name}__${rel_label}__lib" target_name)

			add_library(${target_name} STATIC ${support_files})
			set_target_properties(${target_name} PROPERTIES
				OUTPUT_NAME "${dir_name}"
				C_STANDARD 23
				C_STANDARD_REQUIRED ON
				C_EXTENSIONS OFF
			)
			target_include_directories(${target_name} PRIVATE
				"${src_dir}"
				"${CMAKE_SOURCE_DIR}/Data Structures"
				"${CMAKE_SOURCE_DIR}/Algorithms"
			)
			dsa_set_output_dir(${target_name} "${output_dir}")
		endif()
	endforeach()
endfunction()

dsa_register_category("Data Structures")
dsa_register_category("Algorithms")

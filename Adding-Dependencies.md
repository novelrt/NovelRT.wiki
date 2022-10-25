Currently, NovelRT uses the CMake-based `FetchContent` to retrieve dependencies and build them from source. This allows us to let CMake either handle making the dependency project available to us, or to allow us to fine-tune some of the options provided by the module.

In order to add a new dependency to NovelRT's Core, you will need to take a few steps as follows:<br />
_(Please note, this covers basic usage of the `FetchContent` module and is using Box2D as an example - feel free to take a look at [CMake's documentation](https://cmake.org/cmake/help/v3.19/module/FetchContent.html) or [our current dependencies](https://github.com/novelrt/NovelRT/tree/main/internal) for more advanced usage.)_
<br />
<br />
1. Inside of the repo's `internal` folder, create a folder using the name of the dependency (or another name of your choice).<br /><br />
![Showing a new folder called 'Box2D' inside of the 'internal' folder inside the NovelRT repository.](https://user-images.githubusercontent.com/10300290/197859999-b49cfcff-fef4-4947-95d5-099613587799.png)

2. Inside of the new folder you created, create a text file called `CMakeLists.txt`.<br /><br />
![Showing a new file called 'CMakeLists.txt' inside of the 'Box2D' folder inside created in Step 1.](https://user-images.githubusercontent.com/10300290/197860294-454341d2-696a-488e-aa72-383d9ba67191.png)

3. Open the newly created `CMakeLists.txt` file, and paste the following:
```
include(FetchContent)
message(STATUS "Fetching [Dependency Name]")

FetchContent_Declare([Dependency Name]
  URL [Dependency Source URL]
  URL_HASH SHA512=[SHA512 of Dependency Source zip/tgz/etc.]

  PREFIX "${CMAKE_CURRENT_BINARY_DIR}"
  TMP_DIR "${CMAKE_CURRENT_BINARY_DIR}/tmp"
  STAMP_DIR "${CMAKE_CURRENT_BINARY_DIR}/stamp"
  DOWNLOAD_DIR "${CMAKE_CURRENT_BINARY_DIR}/dl"
  SOURCE_DIR "${CMAKE_CURRENT_BINARY_DIR}/src"
  SUBBUILD_DIR "${CMAKE_CURRENT_BINARY_DIR}/build"
  INSTALL_DIR "${CMAKE_CURRENT_BINARY_DIR}/inst"
  LOG_DIR "${CMAKE_CURRENT_BINARY_DIR}/log"
)

FetchContent_MakeAvailable([Dependency Name])
```
You will need to replace the following:
* Replace `[Dependency Name]` with how you will identify the dependency (Please keep in mind that this name is **case-sensitive**.)
* Replace `[Dependency Source URL]` with the URL for the dependency's ZIP/Tarball package
* Replace `[SHA512 of Dependency Source zip/tgz/etc.]` with the SHA512 for the dependency's ZIP/Tarball package<br/>

![Showing the modified contents of 'CMakeLists.txt' inside an IDE](https://user-images.githubusercontent.com/10300290/197863691-c00155b5-fd6a-4fe8-87fa-dafb4e0f5490.png)

4. Open the `CMakeLists.txt` file inside the `internal` directory itself, and add the following prior to the `NOVELRT_BUILD_TESTS` if statement:<br />
`add_subdirectory([Directory Name of Dependency])`<br /><br />
![Showing the modified contents of 'CMakeLists.txt' from the 'internal' directory inside an IDE](https://user-images.githubusercontent.com/10300290/197864349-284c050b-f2ca-4173-8e99-d0a768094ad3.png)

Now, as long as there's nothing wrong with any of the information you provided in either of the `CMakeLists.txt` files, you should be able to re-configure NovelRT with CMake and it should begin to download and prepare your dependency to be built!

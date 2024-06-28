Welcome to the Qinti developer collaboration guide!

Below you can find the information you need to contribute to the project. 
If you have any questions or need assistance, please don't hesitate to contact the developer.
 
 
 
## Opening and running the project

1. Clone this repo (don't run it yet):
   > git clone https://github.com/Samachiy/Qinti.git
   
2. Clone Guion addon:
   > git clone https://github.com/Samachiy/Guion.git
   
3. Copy Guion/addons into Qinti/
4. Download Godot from: https://godotengine.org/download/3.x/
5. Run the project

<br/><br/>


***


## Adding compatibility to a local backend

### 1. Connecting to the API of the new backend

To prepare the connection to a new local server API, there are a set of templates that already take care of the communication with the rest of the program and error handling. Because of this, it is just necessary to add the API endpoints and the endpoint payload. 

The language is GDScript, which is very similar to Python, so if you are already familiar on how to write in either GDScript or python, you are good to go.

If you encounter a problem with the steps or have recommendations to improve them, please feel free to contact the developer or edit the file and open a pull request! 

The steps are as follows:

1. In the main project directory, go to server/templates/ and duplicate all the files that start with "api_template"

2. Replace the "api_template" part of the name of the files with the name of the new backend and move them to server/available_apis/

3. On the file server/available_apis/{new_backend}_main.gd that you just created, add as second code line in the file:
```
class_name {new_backend}_API # This will create a new class inherited from DiffusionAPI
```

4. Override all the functions in the templates copies with the information indicated in the comments of each function. The templates are divided in modules, each template being one module. The program is designed to function properly in the case a module is missing or can't be added due to a lack of a feature in the backend, but the main template must be added and filled.

<br/><br/>

Some functions in the template require returning an "ImageData" function, since it is a custom class, its documentation can't be found inside Godot. So it will be placed here instead:

<br/>

#### ImageData

Datatype that contains image data, it performs operations like converting it into different classes like Image, ImageTexture, String; and can open images both in different formats and different extensions.

| Enumerations | Description |
| :-------- | :------- |
| OTHER | Value of 0. Represents an image extension that is not supported |
| PNG | Value of 1. Corresponds to an image of .png extension|
| JPG | Value of 2. Corresponds to an image of .jpg or .jpeg extension|
| BMP | Value of 3. Corresponds to an image of .bmp extension|
| TGA | Value of 4. Corresponds to an image of .tga extension|
| WEBP | Value of 5. Corresponds to an image of .webp extension|



| Properties | Description |
| :-------- | :------- |
| base64: String | Base 64 encoded string containing the image data |
| image: Image  | Image object of the image |
| image_extension: int | Extension of the image, it corresponds to the enumerated values of ImageData |
| image_name: String | Name of the image |
| is_ready: bool | Whether there is data loaded |
| path: String | If the image was opened from the file system, it will contain the original path, otherwise it will be empty |
| raw_image_data: PoolByteArray | Array of bytes containing the image data |
| search_data: String | Extra information used for matching the image with a String |
| texture: ImageTexture | ImageTexture object of the image |



| Method | Description |
| :-------- | :------- |
| get_extension_int | Returns the extension of a loaded image in the format of an int. The value corresponds to the enumerated values of ImageData |
| get_base64() | Returns a base64 String containing the image information |
| get_image_object() | Returns an Image object |
| get_image_texture() | Returns an ImageTexture object |
| get_size() | Returns a Vector2 corresponding to the image size |
| is_valid_image_type(image_name_to_check: String, error_msg: bool = false) | Checks if the path or image name corresponds to a supported image type according to the image extension. If error_msg is true, it will raise an error if the image is not supported. |
| load_base64(raw_image_base64: String, image_extension_: int = -1) | Loads the image data from the base64 String. It can receive an extension enumerator. If the extension is -1, the extension will be extracted form the base64 String |
| load_data(raw_image_data: PoolByteArray, image_extension: int) | Loads the data in raw_image_data according to the image_extension. The extension corresponds to the enumerated values of ImageData |
| load_image_object(image_to_load: Image) | Loads an object from the in-built class Image |
| load_image_path(image_path: String) | Loads the image data from a path in the file system |
| load_texture(texture_to_load: Image) | Loads an object from the in-built class Texture |
| match_string(search_string: String) | Returns true if the image_name or the search_data contains the search string, false otherwise |
| save(save_path: String, datetime_on_default: bool = true, overwrite: bool = true) | Saves the image on the filesytem, at save_path. If the path doesn't contain the image name, it will use the ImageData name. If datetime_on_default is true then the datetime will be added to the beginning of name, but only if the path doesn't contain the image name. If overwrite is true, the image will overwrite any existing image of the same name, otherwise, it will add "_{int}" at the end of the name to create a unique name |
| set_name(name: String) | Sets the name of the image, which will be used when saving the image if the provided path doesn't contain the image name |


Example:
```
    # Creating a new image data from a path
	var image_data = ImageData.new("New image")
	image_data.load_image_path("path/to/image")

    # Converting a base64 String and into a PoolByteArray (array of bytes)
	var image_data = ImageData.new("New image")
	image_data.load_image_path("base64 String")
	var byte_image = image_data.raw_image_data
```

<br/><br/>

### 2. Adding the new backend as option during set up

1. First, we have to add a LocalRepo class corresponding to the new server (It doesn't matter if the new backend doesn't use a repository, it's just there so that the program can recognize the new backend). On server/available_repositories create a new script called repo_{new_backend}.gd and paste the following code:
```
extends LocalRepo

class_name {new_backend}_Repo # Replace {new_backend} for the name of the local backend here
```

2. Open server/installer_components/local_backend.gd and in the "servers" dictionary, add the following key and value pair, replacing the information with that of the new server:
```
	"New Server": RepoData.new(PCData.new() 
			).set_start_script_linux("linux_start_script.sh", "--arguments"
			).set_start_script_windows("windows_start_script.bat", "--arguments"
			).set_start_args_amd("--amd_only_arguments" # Feel free to remove this line if there aren't any
			).set_start_args_nvidia("--nvidia_only_arguments" # Feel free to remove this line if there aren't any
			).set_url("https://github.com/USER/REPO.git" # If the local backend doesn't correspond to a git repo, feel free to delete this line
			).set_api(AutoWebUI_API # Replace this with the class name of the API created before
			).set_class(AutoWebUI_Repo # Replace this with the class name of the LocalRepo created before
			).set_versions("main", [], true, "main" # Feel free to delete this if the set_url() was deleted for not having a git repo
			).set_id("id")
```

<br/><br/>

### 3. Using and testing the new backend

To use or test the new backend, there are two options:

1. On the menu bar on top of the program, go to "server" > "reinstall or change server" and the dialog to open or install a backend will be displayed. You can then open the newly added backend.

2. Delete the global save file, once you open the program again, you will be greeted with the dialog to open a backend. You can then open the newly added backend. The path of the global save file depends on your operating system.

| OS | Path |
| :-------- | :------- |
| Windows | %APPDATA%\Godot\app_userdata\Qinti\saves\ |
| macOS | ~/Library/Application Support/Godot/app_userdata/Qinti/saves/ |
| Linux | ~/.local/share/godot/app_userdata/Qinti/saves/ |

A recommendation for testing the backend is to run the server externally. Qinti, before trying to run the server, will try to connect to it using the URLs provided on the template. 
It is preferable this way because the call to shutdown/close the backend is not called when stopping execution of the program via the Godot IDE, which means the only way to close the backend in that case will probably be to terminate it via the task manager

***


## Adding a language to the UI (pending)
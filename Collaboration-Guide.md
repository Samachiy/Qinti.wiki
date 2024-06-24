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


## Adding compatibility to a local backend (still pending to add more details)

### Connecting to the API

To prepare the connection to a new local server API, there are a set of templates that already handle the communication with the rest of the program and error handling, so it's just necessary to app the API endpoints and the endpoint payload. The steps are as follows:

1. Go to server/templates/ and duplicate all the needed files

2. Replace the "api_template" part of the name with the name of the new backend and move them to server/available_apis/

3. On server/available_apis/{new_backend}_main.gd that you just created, add after "extends DiffusionAPI" as second line:
```
class_name {new_backend}_API # This will create a new class inherited from DiffusionAPI
```

4. Override all the functions in the templates copies with the requested information. The templates contain all the needed functions along extensive comments indicating what to fill each function with.

### Adding the new backend as option in Qinti

1. First, we have to add a local repo corresponding to the new server (It doesn't matter if the new backend doesn't use a git repository, it's just so the program recognize the new backend). On server/available_repositories create a new script called repo_{new_backend}.gd and paste the following code:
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

## Adding a language to the UI (pending)
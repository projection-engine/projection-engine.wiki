## Overview
In the content browser view you are able to rename, move, delete, create, open and upload files. 

![overview](https://github.com/projection-engine/wiki-images/blob/main/content-browser/overview.png?raw=true)

## Header options
In the header of the view you can interact with multiple options, those options are the following (in order):
![header](https://github.com/projection-engine/wiki-images/blob/main/content-browser/header.png?raw=true)
1. **View switching**: Used to change / close the current view window
2. **Back**: Returns to previously visited folder
3. **Forward**: Forwards to the next action after backtracking (option above)
4. **Directory above**: Goes to the parent directory from the current one
5. **Refresh**: Refreshes files
6. **Add folder**: Creates a new folder on the current directory
7. **Star**: Adds current directory to the bookmarks list
8. **Filter**: Filters by file type (across all files)
9. **Path navigation input**: Allows you to see and change the current navigation path (if path inputted doesn't exist, nothing will happen otherwise you will navigate to the directory)
10. **Search**: Searches for name across all files
11. **View**: Hide / show navigation structures
12. **Select**: Selection options for current directory
13. **Import**: Import file from local machine


## Sidebar
Intended for basic directory navigation and bookmarks.
![sidebar](https://github.com/projection-engine/wiki-images/blob/main/content-browser/sidebar.png?raw=true)

You can navigate through your bookmarks and directories (located on the root folder) via the respective accordions.

## Importing a mesh
To import a mesh you will need firstly to have a compatible model that follows these requirements:
- Be a `glTF2` file
  - Embedded format
  - Separate format (images and buffers on separate files)
  - **OBS**: there is currently **NO** support for ***binary(glb)*** or ***compressed(Draco compression)*** files
- Model contains UV data
  - This is required for the engine to compute normals / tangents and bi-tangents (necessary for PBR rendering)
  - It is recommended that the model also includes normal and tangent data, if it isn't present the importer will compute them while processing the data.

You can select the import button on the top right of the view and select you `.gltf` file, after that the engine will automatically load the scene to the current level.

After importing is done a new folder containing the files will be created on the current directory, this folder will contain:
1. Scene file for every scene present on the gltf model
2. Folder for every scene present on the file containing the individual entities/meshes, images and materials that compose the scene.

You can add the imported scene or meshes to the viewport by dragging them and dropping on the viewport window.

## Importing images
You can import `png`, `jpeg` and `jpg` files by selecting the import option. They will be added to the current directory.

## Context menu
![context](https://github.com/projection-engine/wiki-images/blob/main/content-browser/context.png?raw=true)
If you trigger the context menu on the folder itself you will be able to interact with the following options:

1. Paste: pastes the currently selected file (if existent)
2. Back: Navigates to previously visited folder
3. Forward: Forwards the previous `back` action
4. Refresh: Refreshes the files
5. Go to parent: Navigates to direct parent of current directory
6. New folder: Creates new folder on current directory
7. Open with explorer: Opens current directory on explorer window
8. New material: Creates new material file for later changes
9. New script: Creates template JS script

## File context menu
![context-file](https://raw.githubusercontent.com/projection-engine/wiki-images/main/content-browser/context-file.png)
To trigger the context menu for a file simply click the right mouse button and a pop-up should appear with the following options:
1. Rename: Opens rename input
2. Delete: Permanently deletes file/folder
3. Cut: places file on cutting storage
4. Paste: Pastes files on cutting storage to folder (if the context was triggered on a folder otherwise nothing will happen)

## Moving files
You can move files by dragging and dropping them on the desired folder
You can also cut a file and paste it on the desired folder.

This is a blog about loading files in v0.

## The premise
A core feature of Mica Studio is the ability to open a folder and display all files and folders in that folder on a TreeView. The contents of a folder are displayed in alphabetical order with all folders shown before all files. The [first blog](https://github.com/FireCubeStudios/Mica-Studio/wiki/Creating-a-code-editor-in-WinUI-3-for-fun-%231) goes a little bit over the current implementation but basically the TreeView displays a tree like data structure of nodes which can have child nodes. It is a given that folders can have child nodes consisting of files/folders meanwhile files are leaf nodes and can not contain any children for now.

I want to figure out what is the fastest way to display files/folders in the TreeView when opening a folder. We do not concern ourselves with contents of sub folders. 

The Mica Studio TreeView node contains file name, a corresponding string "path" and most importantly an ObservableCollection of children which we display with x:Bind. The class looking something like:
```
public partial class FolderNode : ObservableObject, IExplorerParentNode
{
       public string DisplayName;
       public string FilePath;
       public ObservableCollection<IExplorerNode> Children; // All the files and folders in this folder

       public void Expanding(); // Called when expanding a folder in the TreeView (load the items in this call)
}
```
To benchmark the performance we will be using a simple StopWatch class. The current tests will involve opening the System32 folder which on my computer has 4681 items. I also decided to test how fast it would be to iterates folder contents without displaying to the UI and then with displaying to the UI aka x:Bind to the "children" ObservableCollection

## Using WinRT FileSystem API

The WinRT File API is very nice to use so it was the first API I used to get contents of a folder. The code is very straightforward:
```
	StorageFolder folder = await StorageFolder.GetFolderFromPathAsync(FilePath);

	// Get subfolders
	var subFolders = await folder.GetFoldersAsync();
	foreach (var subFolder in subFolders)
		Children.Add(new FolderNode(subFolder.Path));

	// Get files
	var files = await folder.GetFilesAsync();
	foreach (var file in files)
		Children.Add(new FileNode(file.Path));
```

- To load System32: 11773 ms
- To load System32 while displaying to TreeView UI: 17026 ms

These results were surpsingly slow for me but upon digging further it turns out WinUI 3 interop with CSWinRT and some other stuff causes the WinRT File API to be slow. It might be interesting to see if it is faster in UWP or C++ WinUI 3.

## Using the System.IO FileSystem API

The System.IO API is easy to use too eventhough it does not have as many convenience features as the WinRT API.
```
	// Get subfolders in this folder
	var subFolders = Directory.GetDirectories(FilePath);
	foreach (var subFolder in subFolders)
		Children2.Add(new FolderNode(subFolder));

        // Get files in this folder
        var files = Directory.GetFiles(FilePath);
        foreach (var file in files)
		Children2.Add(new FileNode(file));
```

- To load System32: 15 ms
- To load System32 while displaying to TreeView UI: 4346 ms

This was considerably faster than the WinRT API especially when iterating folder contents without displaying it to the UI.

## Using Win32 FileSystem API directly
I decided to try the Win32 API directly with p/invoke calls to FindNextFileW and other functions. ChatGPT generated the code for this test and the results are:

- To load System32: 59 ms
- To load System32 while displaying to TreeView UI: 11302 ms

## Observing a crucial mistake

I could not find any other methods on iterating files/folders easily to try so it was now time to look into optimising the fastest method found which was the System.IO one. I took a closer look at the code by setting break points at each step to see how long they take and here were the results:
- 7 ms - to call Directory.GetDirectories
- 38 ms - to loop over files and add them to ObservableCollection
- 9 ms - to call Directory.GetFiles
- 4350 ms - to loop over files and add them to ObservableCollection

with listview:
- 5 ms
- 13 ms
- 5 ms
- 114 ms

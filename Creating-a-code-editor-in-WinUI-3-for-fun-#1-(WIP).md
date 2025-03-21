# ongoing blog posts

This is the first of hopefully many "blog posts" detailing the journey of creating this code editor. Now you might be thinking why am i subjecting myself to this? Well I can't provide a good reason for you but for me I think hopefully this could be a learning experience to explore a implementing such a challenging project.

My final goal for this code editor is to be vscode-like including support for extensions, debugging, terminal etc. This is probably not a feasible goal by myself but I like to aim high. My reasonable goal for v0 is to be able to open a folder, display the folder contents in a treeview, open a file in a new tab, sync the tabs and treeview selection, display a code file with syntax highlighting and some more.

For this project I will be using a scintilla wrapper called WinUIEdit by the excellent developer BreeceW [WinUIEdit repository](https://github.com/BreeceW/WinUIEdit). Scintilla is a powerful text editing component which allows for very fine tuned control which can be built upon to implement a wide variety of features. The full documentation is [here](https://www.scintilla.org/ScintillaDoc.html). In the future I may implement my own text editing component instead of using Scintilla but for now it is sufficient.

## Loading files

TLDR: Winrt load files slow, lazy load faster and win32 api faster

## Syntax highlighting

Scintilla uses [Lexilla](https://github.com/ScintillaOrg/lexilla) which are lexers for Scintilla to support syntax highlighting and code folding. There are quite a few lexers available for several languages implemented by various authors. The WinUIEdit Scintilla library contains a bunch of these lexers to support several languages by default with all you need to do is specifying the language like so for c#:

`<editor:CodeEditorControl x:Name="ScintillaEditor" HighlightingLanguage="csharp"/>`

 However I want to support a wider range of languages and one way I could do this by writing a lexer for each language however that is simply not feasible for me to do. Instead after some consideration I have opted to try to implement support for "textmate" grammars and themes for syntax highlighting. VSCode uses textmate too and there are a wider variety of languages supported with this format. The process of implementing support for textmate is very interesting and will be covered in an upcoming blog post.
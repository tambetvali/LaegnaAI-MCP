This is nice MCP app and I give the source instructions here and link to any direct results or ones with simple referration of this or more specific task before it, all in the head of this repo:

> Let's create a medievial metal-craft-ship page, and create images for it's user interface; if you can control the whole process create images which contain clips you can use in UI, by pointing to same image but clipping the content - especially if it would be optimized and fast. In latter case, you can try to extend the UI.
> 
> This is the AI tool creator of the following parts:
> 
> about(?what) - a built in function, which can return about messages or list of possibilities, it also contains help; user can add strings of possible "whats" in title-looking input with coding font and design, and dictionary explanation as well as alternative spellings below; calling just about() gives the default, unremovable "ABOUT", where what=about and which is always at beginning of list; below the box user can set length limit to 100, 200, 500 or 1000 or unlimited for every box an AI must process, length, estimated token length is given about each large box in separate, also the whole items with the large box, titles and small additionals, as well as each series; the full size is given at top, which estimates the size AI gets if it uses all tools in row to get all data, always only the max verbose variant, and tries to keep it in context - what is the AI actual, is the whole imaginable at the end if it's ran in separate concept?
> 
> book() - this function is optional and can be disabled; it returns the full-summary most verbose content of all; if verbosity can be changed then about and book as well as others where possible, should allow to change that; such as each input could have several alternatives with input size, and configuration(s) or AI-access to ones allow to choose.
> 
> User can add functions:
> 
> Limit-selectable docstring of function.
> 
> Function tab 1 "Automator":
> 
> - each input name, parameters as separate add-remove list, and for each input, docstring can be given.
> - docstring formats are suggested and change by selected language.
> - inputs are converted to Excel table, with inputs in one and outputs in other row, and intermediate-able table cells around, but not many; with free, fully downloadable and functional library right in our repo, user can use Excel-like or Spreadsheet syntax *but know the full implementation name and dialect so that user can check for errors, and it must have nice documentation on it's own, and it should be most elegant spreadsheet language also suitable for highest variation of users.
> 
> Function tab 2 "Instruction":
> 
> User can enable checkbox to add automatic short docstring to use instruction to finish the work after processing the input-output pair, and how to write them has short documentation for our system user, as every other thing, about how to write them and what the most of implementations would understand best; I/O pairs could be AI-processed. This can be set to default by clicking trash can icon after checkbox.
> User can write additional text to docstring-always-visible, which is preprocessing instruction and which could include additional parameters to be calculated from base parameters; so that if AI knows it's base parameters, it pre-creates these, and they are defined here in this section but appear in spreadsheet, and not in main parameter list.
> User can write instruction to be processed after function ran.
> 
> At top, user can choose whether there is only AI (default) or AI and function:
> - Only AI only lets user to write AI instruction.
> 
> AI instruction in both cases is longer than single instruction:
> - instructor(?docsstringcode) contains all existing function instructions with notice if it's not the only thing there, and additionally user can add custom page not associated to main function list.
> 
> Function can be set to dynamic or static, which affects it all:
> - Dynamic functions all use single call interface, which appear when any of them appears, and has function name as input, and optional parameters; there are as many optional parameters ?p1, ?p2, ?p3 etc. as many parameters user defines - manpages can "Include" these dynamic subfunctions, which also can be set to AI, or function and AI, but work through help pages, dynamic functions and referencing.
> 
> Add features as needed.
> 
> For about, create all about pages:
> - Set main links, associate with github, facebook, X and other networks, set name, birth date, image etc.; but uploading image does not include or upload it: instead, it adds image name to box where user can add full relative link anyway / otherwise, attachment folder structure would appear from other supertab where user can organize folders, then open from these - in such case *iff such archives are included, user must download zip*.
> 
> User must be able to select between simple FastMCP, complex python, node.js, go and other meaningful platforms, including preferrably C# and ProLog and the logical language where it would be most efficient; ideally, some Coq or Isabelle proof sheets follow - but this might be overkill, because rather do it within my 15 atoms.dev diamonds altough these could be spent fully, but with little buffer in regards to whether bug fixing and other things follow - try to finish in time.
> 
> It allows users:
> - Main goal, simple users achieve full-taskwritten toolbox, which has also about box which can already trigger things in AI; you should also define semantic trigger syntax and allow user to add trigger instructions and associated function calls when triggered; for function call result there is no limit because the length can be given in function's docstring, and for docsctring it can be turned off; for variable name or function name, strict semantic and syntax check is always used.
> - If testing, you could allow autogenerating a set of tests and then unit testing the results whether these are proper mcps, AI-Model Context Protocol plugin partlets.
> 
> Allow user to get full-visual, Studio-like interface to develop AI mcp module, to naturally *connect both to their profile, but also to set of document collections and their owned links*; ideally they can add link collections, and album collections which link to external image files but show them inside, and show them as album - user is asked only for link and can describe an image for AI; other resources such as tables etc. can be used and each is converted to json, responded by an AI, if you want you can implement other functions to search, index etc. json formats.

Lists of possible combinations always enables a path to reach it, such as getting function list, then calling the function and getting the list of alternatives in result; special outputs should be reserved throughout it all, and documented in way that user cannot alter this - AI instruction, where AI can go to deeper view of how to use AI instructions and other things, and enable the flow of events or hook positions so that they are fully fulfilled.

User *can easily create it without math*, and the path which keeps it understandable for all, such as not enabling functions but only AI functions by default and having it fully documented, is special, more visible parts and highlight buttons, while what needs excel and function understanding is less visible.

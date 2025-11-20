---
trigger: always_on
---

# SEARCHING FOR FILES (whenever you search for a file)
lookup C:\Projects\Default_Uno_Project\Default_Uno_Project\memory-bank\folder_tree.txt
if you don't find the file in there update the file tree using the command
```
tree -L 4 -a -I "*.|node_modlues|.git|__pycache__|.DS_Store|.pytest_cache|.vscode|.next|node_modules|" > C:\Projects\Default_Uno_Project\Default_Uno_Project\memory-bank\folder_tree.txt
```
than try once more to find the file, if you still cant find the file use other searching methods to locate the file.
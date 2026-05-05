# Linux is based on CLI (Command Line Interface)

means that Linux is mainly operated using text commands instead of graphical buttons.

**What is CLI?**

CLI (Command Line Interface) is a way to interact with the computer by typing commands in a terminal.

In Linux, this terminal is called the Shell (like Bash).

"Kernel" is the core component of an operating system (Linux). it can change Human language into Machine language.

**COMMANDS**

Showing the name of OS = uname

Show the name of computer = hostname

Forget username = whoami

How many users connect and time = uptime

show time = date

calendar = cal month year * full year calendar = cal year * calendar for current 3 month = cal -3

for clear screen = clear ctrl+l

show hard disk pertition = df -h (h = human review) (linux hard disk pertition called Mountpoint)

show location/present working directory = pwd

show folder/file = ls ls / (/ = root) * show folder/file in long list format = ls -l ls -l / (first character 'd'= directory, first character anything except 'd'= file)

show home location = cd cd / (cd = changed drive) * backward location = cd ..

make new directory = mkdir 'directory  name' (1st root = user, 2nd root = group) (if the number 1 = file, if the number 2 or more = directory) (2 is default directory number. more than 2 shows subdirectory)

show the list as the time of modification = ls -tl

reverse the list as the time of modification in long list format = ls -rtl

show hidden files/directories = ls -a (which files/directories start with '.' those are hidden)

show hidden files/directories in long list format as time of modification in reverse order = ls -altr

to distinguish directories/files = ls -p (which end with '/' are directories)

comma between 2 names/files/directories = ls -pm

create subdirectory/child directory = mkdir 'parent directory name' / 'subdirectory name'

create parent directory & sub directory together = mkdir -p 'parent directory name' / 'subdirectory name' (p = path)

create new file = touch 'file name'

create file in a directory = touch 'directory name' / 'file name'

redirect content into a file = ls -l > 'file name'

show the content of file (reading mode) = cat 'file name'

calendar redirecting into a file = cal 'month' 'year' > 'file name'

write something into a file = cat > 'file name' (> = write mode)

append/add new content into a existing file = cat >> 'file name' (>> = append mode)

save file = ctrl+d
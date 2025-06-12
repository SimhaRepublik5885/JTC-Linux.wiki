<details>
<summary>Linux File & Navigation</summary>

| FILE / NAVIGATION COMMAND | DESCRIPTION |
| ----- | ----- |
cd | Change Directory; change to home directory
cd.. | Change to parent directory
cd ../_directory_name_ | Change to directory in parent directory
cd _directory_name_ | Change directory to directory_name
pwd | Print Working Directory; show current directory
ls | List all files/folders in current directory
ls -l | Formatted listing
ls -la | Formatted listing including hidden files
mkdir _directory_name_ | Make/Create directory directory_name
rm _file_name_ | Delete file
rm -f _directory_name_ | Force delete file from directory
rm -r _directory_name_ | Delete directory
rm -rf _directory_name_ | Remove directory
rm -rf/ | 
cp _file_name1 file_name2_ | Copy file_name1 contents to file_name2
mv _file_name1 file_name2_ | Rename file_name1 to file_name2
mv _file_name1_ _directory_name_/_file_name2_ | Move file_name1 to directory_name as file_name2
touch _file_name_ | Update file
cat _file_name_ | Display contents of file
cat > _file_name_ | Write contents into file
cat >> _file_name_ | Append contents into file
tail -f _file_name_ | Display contents of file as it grows
</details>

<details>
<summary>Linux Networking</summary>

| NETWORK COMMAND | DESCRIPTION |
| ----- | ----- |
ifconfig | Display IP config
ping _host_ | Ping
whois _domain_name_ | Whois
dig _domain_name_ | Get domain DNS
dig -x _host_ | Reserve lookup host
ssh user@host | Connect to host as user
ssh -p port user@host | Connect using port
ssh -D user@host | Connect & use bind port
wget _file_name_ | Download file
wget -c _file_name_ | Continue stopped download
wget -r _url_ | Download files from url
curl _url_ | Display webpage from url
curl -o _jtcpage.html_ url | Write page to jtcpage.html
</details>

<details>
<summary>Linux Permissions</summary>

| PERMISSION COMMAND | DESCRIPTION |
| ----- | ----- |
chmod | Change permission - 4 = r(read) / 2 = w(write) / 1 = x(execute) / 777 = full permission
sudo | Change user privilege
</details>

<details>
<summary>Linux Processes</summary>

| PROCESS COMMAND | DESCRIPTION |
| ----- | ----- |
ps | Display current active processes
ps aux | Detailed process output
kill pid | Kill process with Process ID (pid)
killall _proc_name_ | Kill all processes name proc_name
</details>

<details>
<summary>Linux System Info</summary>

| SYSTEM INFO COMMAND | DESCRIPTION |
| ----- | ----- |
date | Show current date/time
uptime | Show uptime
whoami | Show who you're logged in as
w | Show who is online
cat /proc/cpuinfo | Show CPU info
cat /proc/meminfo | Show memory info
df | Show disk usage
free | Show memory & swap memory usage
du | Show directory space usage
du -sh | Display readable size in GB
uname -a | Show kernel config
</details>
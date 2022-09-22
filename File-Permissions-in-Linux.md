NOTE: **Root** has to do like ALL of this

how to create groups: "groupadd ___"

add group members (existing users): "usermod -aG groupname USERNAME"

adjust the rwx directory: "chmod +rwx" or -rwx..

file permission for user, groups and other: "setfacl -m u:username:rwx myfolder"

create a file in a folder: "echo "user file" > /groupname/.txtfile"

switch to different user: su - username
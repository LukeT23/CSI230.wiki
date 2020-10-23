Wiki for [user_provisioning](https://github.com/LukeT23/CSI230/blob/master/user_provisioning)

#create a function to check user
checkUser ()
{
 use id command to check for root. 
 if not root exit 1 and error message
 if root proceed to user loop 

source: lecture videos 
}

Use PROGNAME from previous homework to check file passed to the script 

file iteration()
{
 iterate through file and us -d "@" -f 1 to grab name before email 
 user password command devin showed me:   password=$(openssl rand -base64 12); 
 create users using loop from devin's permissions lecture
 use chage as suggested in the script 2 description to make user change password 
 use usermod to add user to a group 

 source: lecture videos 
}

check if current user()
{
 go through etc/passwd and see if user exists. 
 use chpasswd to change the user password and accept the already created password 
 
 source: https://unix.stackexchange.com/questions/477184/changing-a-users-password-within-a-script-doesnt-work
}

send email() 
{
 use s-nail command devon talked about. 
 ????? how? 
 add google smtp info 
 create a read -s variable to read in my hash password 
 userEmail="$(cat $file | grep $user)
 send email 

source: https://stackoverflow.com/questions/60720632/formatting-email-body-in-s-nail-command-bash
}
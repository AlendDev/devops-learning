# Navigation
cd /var/log
ls -lah
pwd

list different files and there directories. Information that can be understood after typing ls -lah: permissions of user, group and others. Who the owner and the group is for that file, directory or link. ls h gives size in a humable readable size. pwd gives as output directory of the current working directory. 

# File operations
touch test.txt
mkdir -p projects/demo
cp test.txt projects/demo/
mv projects/demo/test.txt projects/demo/backup.txt
rm projects/demo/backup.txt

create file then create a path in which we copy the file initially created and make a copy in the directory "demo". Later we move that file into another one which we create called "backup.txt" to later remove it using rm. 

# Viewing files
cat /etc/passwd
less /var/log/syslog
head -n 20 /etc/services
tail -f /var/log/auth.log


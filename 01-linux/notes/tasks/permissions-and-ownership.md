#Create a script and manage permissions:

# Create a script
# echo '#!/bin/bash\necho "Hello DevOps"' > hello.sh
# error because it thought necho was as an interpreter. added echo -e in the begining.

# Make it executable
# chmod +x hello.sh

# Run it
# ./hello.sh

# Change ownership
# sudo chown root:root hello.sh

# Understanding permissions
# ls -l hello.sh
# Output: -rwxr-xr-x 1 root root 32 Nov 29 10:00 hello.sh
# Breakdown: owner(rwx) group(r-x) others(r-x)

# Challenge: Create a file that only you can read/write, but others can only read. Document the command.
# touch hello.txt  
# ls -l to double check
# chmod 644 hello.sh
# ls -l to double kchec
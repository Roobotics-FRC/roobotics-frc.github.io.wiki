```bash
ssh lvuser@roborio-4373-frc.local
```
Password is empty.
You can also ssh into lvadmin (also no password), or run `su lvadmin` after ssh'ing (no password).

If you get a known_hosts error, or a warning about authenticity, remove the line from the `~/.ssh/known_hosts` file (to do so, you can run this:
```bash
vim ~/.ssh/known_hosts #this opens a command, type the following in this window
/roborio
dd #no return after this
:wq
```
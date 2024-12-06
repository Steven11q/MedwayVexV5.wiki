To a complete beginner, to get vscode git intergration to work:
Make sure your logged into your github account
run
git config --global user.name "YOUR_NAME"
git config --global user.email "YOUR_EMAIL"
git config --global credential.helper store (not best practice because it stores your passcode as plaintext but makes life much easier)
git pull 
It will then ask you for your name (copy that from the top left corner)
and then your password, for that go into settings find developer settings, make a classic personal access token, and copy that and paste it as your passcode. I set mine to not expire, again probably not best practice but makes life easier.
After this your account should be all set up
You should be able to open the cloned repo folder with vscode, make edits, and commit them using the source control sidebar. Make sure to write a message when you commit and click the check box in the upper left hand corner. 

If you arent using Vscode, Most of this can be done manually with these four commands 
1. git pull 
2. making edits 
3. git commit -m "your message"
4. git push
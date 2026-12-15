Step 1: Access GitHub Dashboard
• Open browser and navigate to github.com.
• Ensure you are signed in to your account
Step 2: Initiate Repository Creation
• Look at the top right header area of the GitHub dashboard page.
• Click on the + (plus sign) drop-down menu icon.
• Select New repository from the drop-down list.
Step 3: Configure and Create the Repository
• Repository Name: In the name input field, type Repository Name
• Visibility: Public.
• Finalize Creation: Scroll to the bottom and click the green Create repository button.
Step 4: Create a New File via the GitHub Web Interface
• Click “create a new file” hyperlink text located under the Quick setup section.
• Name the file A1.txt in the file path field.
• In the main text editing area, type the content: line1.
Step 5: Commit the Changes
• Click the green Commit changes... button at the top right of the editor.
• Fill the Commit message field (e.g., enter line1).
• Click the final green Commit changes button at the bottom right of the modal to save the
file to the main branch
Step 6: Add the Second Line
1. Open the file A1.txt.
2. Click the Edit (pencil) icon.
3. Add the second line below the existing content:
4.Scroll down to Commit changes.
5. Enter the commit message: add line2.
6. Click Commit changes.
Step 7: Add the Third Line
Step 8: Copy the Repository URL from GitHub
•Navigate to your repository.
•Click the green Code dropdown button.
•Under the Local tab, make sure HTTPS is selected and copy the repository URL.
Step 9: Open the Linux Terminal
• Launch the Ubuntu Terminal application.
• Navigated to the target workspace directory (~/Prg5).
Step 10: Clone the Repository
• git clone <repository_url>
• Example: git clone https://github.com/Repo5.git
Step 11: Navigate to the local clone directory
cd Repo5
Step 12: Display the commit history
git log –oneline
Output:
03b1c92 (HEAD -> main, origin/main, origin/HEAD) add line3
5018945 add line2
1b35bb0 add line1
This displays the existing commit history.
The local main branch and remote-tracking branch origin/main are at the same
commit.
Step 13: Make local changes
Add a new line (line5) to A1.txt
echo “line5” >> A1.txt
Stage the changes:
git add .
Commit the changes:
git commit -m "line5"
Step 14: Verify the local commit
git log - -oneline
Output:
8ff9a71 (HEAD -> main) line5
03b1c92 (origin/main, origin/HEAD) add line3
5018945 add line2
1b35bb0 add line1
The local main branch now contains a new commit named line5, which is not yet
present in GitHub.
Step 15: Make changes in the remote A1.txt file
1. Open the file A1.txt.
2. Click the Edit (pencil) icon.
3. Add the fourth line (line 4) below the existing content:
4.Scroll down to Commit changes.
5. Enter the commit message: add remote line4.
6. Click Commit changes
Step 16: Fetch the latest remote changes
git fetch origin
Explain:
This downloads the latest changes from GitHub and updates the remote-tracking
branch origin/main.
The remote repository now contains a new commit named add remote line4
Step 17: Rebase the local branch
git rebase origin main
Explain:
Git attempts to place the local commit line5 on top of the updated remote branch.
However, a conflict occurs:
CONFLICT (content): Merge conflict in A1.txt error: could not apply 8ff9a71... line5
This happens because both the local and remote changes affect the same file.
Step 18: Resolve the conflict
Open
A1.txt
Git may mark the conflicting portions using:
<<<<<<< HEADRemote changes=======Local changes>>>>>>> line5
Edit the file manually to retain the required changes from both versions and remove
the conflict markers.
Save the file.
Stage the resolved file:
git add .
Continue the rebase:
git rebase - -continue
Git successfully reapplies the local commit.
Output:
Successfully rebased and updated refs/heads/main.
Step 19: Verify the updated commit history
git log --oneline
Output:
8e7dab9 (HEAD -> main) added local line5
97795de (origin/main, origin/HEAD) add line4
03b1c92 add line3
5018945 add line2
1b35bb0 add line1
The local commit is now placed after the latest remote commit.
Step 20: Verify the contents of the file
cat A1.txt
Output from the experiment:
line1
line2
line3
line4
line5
Both local and remote changes are present. Their order depends on how the conflict
was resolved.
Result
Successfully fetched the latest changes from the remote GitHub repository,
rebased the local main branch onto the updated remote branch, resolved the
content conflict in A1.txt, and prepared the rebased changes for pushing to
GitHub.



 
 
Creating a file in main branch 
Step 1: Access GitHub Dashboard  
Step 2: Initiate Repository Creation 
Step 3: Configure and Create the Repository  
Step 4: Create a New File via the GitHub Web Interface  
Step 5: Commit the Changes 
Creating a Branch in GitHub 
Step 1: Click the Branch Selector 
Step 2: Enter the New Branch Name 
Step 3: Verify Branch Creation 
Step 4: Verify the Branch 
Step 5: Make Changes to A1.txt in the Feature1 Branch (GitHub) 
Step 6: Verify the Changes 
Observation: 
• Feature1 contains the newly added line. 
• main still contains the original content. 
Clone and merge 
Step 1: Clone the remote repository 
git clone https://github.com/username/P6.git 
Step 2: Move into the repository 
cd P6 
Step 3: Display all files 
ls -a 
Step 4: Display the contents of A1.txt 
cat A1.txt 
 
Step 5: Display commit history 
git log --oneline 
Step 6: Display local and remote-tracking branches 
git branch -a 
Step 7: Fetch the latest changes from the remote repository 
git fetch origin 
Step 8: Switch to the local main branch 
git switch main 
Step 9: Merge the remote B1 branch into main 
git merge --no-ff origin/B1 -m "merging" 
Step 10: Verify the contents of A1.txt 
cat A1.txt 
Step 11: Display the commit history graph 
git log --oneline --graph –all 
Push the locally merged changes from the main branch to the remote GitHub 
repository. 
Step 1: Execute the push command 
git push origin main 
 
Step 2: Enter GitHub credentials 
Git displays: 
Username for 'https://github.com': 
Enter your GitHub username: 
Next, Git displays: 
Password for 'https://prog@github.com': 
Enter your GitHub Personal Access Token (PAT) instead of your GitHub 
account password. 
Step 3: Verify the changes on GitHub 
1. Open your GitHub repository: https://github.com/P6 
2. Select the main branch. 
3. Open A1.txt. 
4. Verify that it contains: 
            line1 
            B1 
      5. Click Commits to verify that the merge commit “ merging” is present. 
 
 
 
 
 
 Step 1: Access GitHub Dashboard 
• Open browser and navigate to github.com. 
• Ensure you are signed in to your account 
Step 2: Initiate Repository Creation 
• Look at the top right header area of the GitHub dashboard page. 
• Click on the + (plus sign) drop-down menu icon. 
• Select New repository from the drop-down list. 
Step 3: Configure and Create the Repository 
• Repository Name: In the name input field, type Repository Name  
• Visibility: Public.  
• Finalize Creation: Scroll to the bottom and click the green Create repository 
button. 
Step 4: Create a New File via the GitHub Web Interface 
• Click “create a new file” hyperlink text located under the Quick setup section. 
• Name the file A1.txt in the file path field. 
• In the main text editing area, type the content: line1. 
Step 5: Commit the Changes 
• Click the green Commit changes... button at the top right of the editor. 
• Fill the Commit message field (e.g., enter line1). 
• Click the final green Commit changes button at the bottom right of the modal to 
save the file to the main branch. 
Step 6: Copy the Repository URL from GitHub 
• Navigate to your repository. 
• Click the green Code dropdown button. 
• Under the Local tab, make sure HTTPS is selected and copy the repository URL. 
Step 7: Open the Linux Terminal 
• Launch the Ubuntu Terminal application. 
• Navigated to the target workspace directory (~/Prgit/Prg4). 
Step 8: List the directory contents 
• Type the listing command in the terminal prompt. 
ls -a 
Output:  .  .. 
Step 9: Clone the Repository 
git clone <repository_url> 
Example: git clone  https://github.com/Repo4.git 
Step 10: Verify the directory content 
ls -a 
output: . .. Repo4 
Step 11: Enter the clone Directory  
cd Repo4 
Step 12: Check All Files (Including Hidden Ones) 
ls -a 
Step 13:View Commit History 
git log   - - oneline 
Step 14:  Display File Contents 
cat A1.txt 











8. Advanced Git Operations:
Write the command to cherry-pick a range of commits from 
"source-branch" to the current branch.
# Creates a new directory named ex8
mkdir ex8
# Enters the ex8 directory
cd ex8
# Initializes an empty Git repository
git init
# Creates f8.txt and writes line1 into it
echo "line1" > f8.txt
# Adds f8.txt to the staging area
git add f8.txt
# Creates the first commit named commit1
git commit -m "commit1"
# Creates a new branch named source-branch
git branch source-branch
# Switches to the source-branch
git switch source-branch
# Adds line2 to f8.txt
echo "line2" >> f8.txt
# Stages the modified f8.txt
git add f8.txt
# Creates commit2 on source-branch
git commit -m "commit2"
# Adds line3 to f8.txt
echo "line3" >> f8.txt
# Stages modified tracked files and creates commit3
git commit -am "commit3"
# Adds line4 to f8.txt
echo "line4" >> f8.txt
# Stages modified tracked files and creates commit4
git commit -am "commit4"
# Switches back to the master branch
git switch master
# Creates a new branch named target-branch from master
git branch target-branch
# Switches to target-branch
git switch target-branch
# Displays the commit history of source-branch in one-line format
git log source-branch --oneline
# Lists all branches
git branch
# The * indicates the currently active branch
# Copies commit2, commit3 and commit4 from source-branch
# onto target-branch
git cherry-pick 08a3874^..50f1638
#Displays the commit history of target-branch in one-line format
git log --oneline
# Displays the complete detailed commit history
# including commit ID, author, date and commit message
git log









7. Git Tags and Releases:
Write the command to create a lightweight Git tag named "v1.0" 
for a commit in your local repository
# Creates a new directory named ex7
mkdir ex7
# Enters the ex7 directory
cd ex7
# Initializes an empty Git repository in the ex7 directory
git init
# Creates f7.txt and writes "line1" into it
echo "line1" > f7.txt
# Stages f7.txt for the next commit
git add f7.txt
# Creates the first commit with the message "commit1"
git commit -m "commit1"
#Displays the commit history
git log
# Creates a tag named v1.0 pointing to the current commit
git tag v1.0
# Adds "line2" to the end of f7.txt
echo "line2" >> f7.txt
#Stages modified tracked files and creates a second commit named "commit2"
git commit -am "commit2"
#Displays the updated commit history
git log
#Creates a tag named v1.1 pointing to the current commit
git tag v1.1
#Displays the details and changes associated with the v1.0 tag/commit
git show v1.0
















PrgStashing
3.Creating and Managing Branches:
Write the commands to stash your changes, switch branches, and 
then apply the stashed changes
Step 1: Create a project and initialize Git
mkdir StashDemo
cd StashDemo
git init
Step 2: Create file.txt
echo "master line1" > file.txt
Check the file:
cat file.txt
Step 3: Add and commit
git add .
git commit -m "commit1"
Step 4: Create featureBranch
git switch -c featureBranch
Demonstrate STASH
Step 5: Make an unfinished change
echo "branch1" >> file.txt
Check:
cat file.txt
Output:
master line1
branch1
At this point, branch1 is an uncommitted change
Check status:
git status
You will see:
modified: file.txt
Step 6: Stash the unfinished change
git stash
Git temporarily stores the change.
Now check the file:
cat file.txt
Output:
master line1
The branch1 change has temporarily disappeared 
from the working directory.
Check:
git status
The working directory should be clean.
Switch to master
Step 7: Switch to master
git switch master
Check:
cat file.txt
Output:
master line1
Add a line on master if needed
echo “Line2in master” >> file.txt
Stage and commit if new line is added
git commit –am “commit in master”
Return to featureBranch
Step 8: Switch back
git switch featureBranch
At this point, the stashed branch1 change is still safely 
stored in the stash.
Step 9: Bring the stashed change back
git stash apply
check:
cat file.txt
Output:
master line1
branch1
The unfinished work has been restored.
Continue the work
Step 10: Add another line
echo "continuing in featureBranch" >> file.txt
Check:
cat file.txt
Output:
master line1
branch1
continuing in featureBranch
Step 11: Stage the changes
git add .
Step 12: Commit
git commit -m "complete feature branch work"
Step 13: View history
git log --oneline
You should see something similar to:
xxxxxxx (HEAD -> featureBranch) complete feature branch 
work
xxxxxxx commit1




<img width="1920" height="1080" alt="Screenshot 2026-12-13 165121" src="https://github.com/user-attachments/assets/3f9a2bc0-d7e3-4847-9b54-d9b136de429a" />



<img width="1920" height="2560" alt="photo_13_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/561bf420-0999-400b-897a-56b4150c343b" />
<img width="1920" height="2560" alt="photo_14_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/5203c9ce-3d84-4215-ac33-da7d5a20236e" />
<img width="1920" height="2560" alt="photo_15_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/0be5de60-9d28-4042-9b8a-76cd935f623d" />
<img width="1920" height="2560" alt="photo_16_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/45ee25e5-d41b-4969-a29a-af72c7fb2ccd" />
<img width="1920" height="2560" alt="photo_17_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/4dbfc773-5021-402a-99fc-b2d4e7bd9964" />
<img width="1920" height="2560" alt="photo_18_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/889673ff-8600-4a05-843a-24b52a756efb" />
<img width="1920" height="2560" alt="photo_19_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/6552ee26-6623-4b01-af51-43b17985f6b0" />
<img width="1920" height="2560" alt="photo_20_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/5504918e-9e6e-40d7-81e1-18d0dfb13a8e" />
<img width="1920" height="2560" alt="photo_21_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/1d3d6de5-c986-4434-9ad0-0c5043f7103c" />
<img width="1920" height="2560" alt="photo_1_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/604f059c-a620-43b2-a8fd-6630f948978a" />
<img width="1920" height="2560" alt="photo_2_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/9c3801ee-e570-45f1-84b4-7b62bbe04f9b" />
<img width="1920" height="2560" alt="photo_3_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/bfde4f1e-1885-4871-8696-8be3adb19bd9" />
<img width="1920" height="2560" alt="photo_4_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/149839ac-84da-4f3b-a35b-d7cfb4dab852" />
<img width="1920" height="2560" alt="photo_5_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/adac9c15-af7c-4e0f-b037-3e459d6903f7" />
<img width="1920" height="2560" alt="photo_6_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/f795cf6f-c6b5-4462-a0cd-d9475ca99640" />
<img width="1920" height="2560" alt="photo_7_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/67952cb8-f01b-4f58-81ad-caf6fffff336" />
<img width="1920" height="2560" alt="photo_8_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/4733f51f-7c7a-4afa-8b9a-339765f7736f" />
<img width="1920" height="2560" alt="photo_9_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/8db3d3b2-0cf0-4186-9be8-5fa783c1e7d5" />
<img width="1920" height="2560" alt="photo_10_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/69fcf1fd-c087-4d48-bbbb-8148d18bb01a" />
<img width="1920" height="2560" alt="photo_11_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/035f596d-c574-42d5-8eef-690fa33360c0" />
<img width="1920" height="2560" alt="photo_12_2026-12-15_18-51-20" src="https://github.com/user-attachments/assets/a49c77ff-02a1-4eff-ab24-18d245aed85c" />


# 0430_hw_linux_and_git

![afrosamurai.jpg](/images/afrosamurai.jpg "Cloud Proving Grounds - Wolfpack")

![AWS](https://img.shields.io/badge/AWS-Cloud-orange?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-%E2%89%A51.9-844FBA?style=for-the-badge&logo=terraform&logoColor=white)
![CloudFront](https://img.shields.io/badge/CloudFront-Edge_Security-yellow?style=for-the-badge&logo=amazon-aws)
![WAFv2](https://img.shields.io/badge/AWS_WAFv2-Real_Time_Logging-red?style=for-the-badge&logo=amazonaws)
![Bedrock](https://img.shields.io/badge/Amazon_Bedrock-Auto_IR-black?style=for-the-badge&logo=amazon-aws)
![Multi_Region](https://img.shields.io/badge/Multi_Region-Transit_Gateway-blue?style=for-the-badge)
![Compliance](https://img.shields.io/badge/Compliance-HIPAA_Inspired-purple?style=for-the-badge)
![Observability](https://img.shields.io/badge/Observability-CloudWatch_&_Bedrock-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Production_Grade-success?style=for-the-badge)

---

## Variables

BASE_DIR="/c/Users/cside/Documents/TheoWAF/cloud_foundations"
BACKUP_DIR="/c/Users/cside/Documents/TheoWAF/cloud_foundations_logs_backup"

## The 12 Commands used

1. **Clear the terminal for a clean look:**
clear

2. **Print the current date/time to track when the backup happened:**
echo "Backup started at:"
date

3. **Print the current user running the script:**
echo "Running as user:"
whoami

4. **Create the backup directory (if it doesn't exist):**
mkdir -p "$BACKUP_DIR"

5. **Navigate into the source directory:**
cd "$BASE_DIR"

6. **List the files being backed up (just for the log):**
echo "Files found in source:"
ls -1

7. **Count the number of files in the directory:**
echo "Total file count:"
ls | wc -l

8. **Check disk usage of the source folder:**
echo "Size of source data:"
du -sh "$BASE_DIR"

9. **Perform the actual copy (Quietly):**
cp -rf . "$BACKUP_DIR" 2>/dev/null

10. **Change directory to the backup location to verify:**
cd "$BACKUP_DIR"

11. **Create a "success" timestamp file inside the backup folder:**
touch backup_completed.txt

12. **Final Poem Output (Final command):**
use echo to print your favorite poem to the console:

"If we must die—let it not be like hogs
Hunted and penned in an inglorious spot,
While round us bark the mad and hungry dogs,
Making their mock at our accursed lot.
If we must die—oh, let us nobly die,
So that our precious blood may not be shed
In vain; then even the monsters we defy
Shall be constrained to honor us though dead!

Oh, kinsmen! We must meet the common foe;
Though far outnumbered, let us still be brave,
And for their thousand blows deal one death-blow!
What though before us lies the open grave?
Like men we’ll face the murderous, cowardly pack,
Pressed to the wall, dying, but—fighting back!"

... (Claude McKay, 1919) ...

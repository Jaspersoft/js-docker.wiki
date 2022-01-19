## Steps to add the files
Follow below steps to add all the files from the cumulative hotfix zip
1. Download the cumulative hotfix from the support portal
1. unzip the cumulative hotfix and also zip files under the cumulative hotfix files
1. Place all the files from js-install.zip  in buildomatic-customizations
1. Places all the files from jasperserver-pro.zip in jasperserver-customization
1. Rebuild the docker images

## Steps to delete the files
Go to the README.md file for corresponding directory to see if any files are deleted in **Deleted files** section

### For Windows:

1. Open the jasperserver-pro.war as Archive using ZIP tool
1. Delete the required jars/files

### For Linux
1. Go to the jasperserver-pro.war directory 
1. Run zip -d jasperserver-pro.war "<files with full path>" (for ex: zip -d jasperserver-pro.war ""WEB-INF/lib/log4j-api-2.13.3.jar") 
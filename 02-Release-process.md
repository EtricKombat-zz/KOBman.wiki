# Release process

note : 

0. KOBman dev repo should be in home directorym($HOME)
1. KOBMAN_NAMESPACE environment variable should "EtricKombat" (echo $KOBMAN_NAMESPACE)
2. Should be in right branch (eg : git checkout -b feature_branch)
2. Branch name change for release.sh , dopublish.sh (should replace refernce of "master" branch with right branch "feature_branch"). 
3. gitignore for *.zip file should removed from dist branch 
4. ./bin/release {version_tag}
5. ./bin/dopublish {version_tag}
6. After release should check the namespace of get.kobman.io file in the dist branch

7. Release process for KOB-email-verificatiion : https://github.com/EtricKombat/KOB-email-verification/pull/7/files

https://github.com/orgs/hyperledgerkochi/projects/3

https://github.com/hyperledgerkochi/KOBman/issues

https://github.com/hyperledgerkochi/KOBman/blob/master/docs/KOBman%20Script%20Review%20Checklist.md
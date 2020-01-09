1. Se la libreria Angular portofino (directory ui) è stata modificata dall'ultima release:  
  1.1. Cambiare la versione in `ui/projects/portofino/package.json`  
  1.2. Cambiare la versione in `ui/package.json`  
  1.3. Aggiornare la versione in `portofino-war-archetype/src/main/resources/archetype-resources/src/main/frontend/package.json`
2. `mvn versions:set -DnewVersion=5.x.y`
3. Review `CHANGELOG.md`
4. `mvn -DperformRelease=true clean package deploy`  
  4.1. su Linux (Ubuntu) senza GUI:  
       `gpg-agent --daemon mvn -Dgpg.executable=gpg2 -DperformRelease=true clean package deploy`
5. Sonatype https://oss.sonatype.org/#stagingRepositories  
  5.1. download demo-tt and do a quick test (CRUD, wizard)  
6. Publish the portofino library to NPM (if modified):  
  ```
     cd ui
     npm run publish-lib
  ```
7. Build and test oneclick:  
  7.1. cd oneclick  
  7.2. edit `local.py`  
  7.3. `./oneclick.py`  
  7.4. test app and wizard in `build/`  
8. Close & release Sonatype repository
9. commit & tag:
  ```
     git commit -am "Update to version 5.x.y"
     git tag -a 5.x.y -m "Version 5.x.y"
     git push origin 5.x.y
  ```
10. publish to SourceForge:  
  10.1. copy `oneclick/build/portofino-5.x.y.zip` to SourceForge  
  10.2. Generate javadoc (command in pom.xml), zip and publish to SourceForge  
  10.3. `mvn assembly:assembly` and publish `target/portofino-5.x.y-src.zip` to SourceForge  
12. set next snapshot: `mvn versions:set -DnextSnapshot`  
13. commit & push
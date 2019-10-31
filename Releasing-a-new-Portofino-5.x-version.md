1. Se la libreria Angular portofino (directory ui) è stata modificata dall'ultima release:  
  1.1. Cambiare la versione in `ui/projects/portofino/package.json`  
  1.2. Cambiare la versione in `ui/package.json`  
  1.3. Aggiornare la versione in `portofino-war-archetype/src/main/resources/archetype-resources/src/main/frontend/package.json`
2. `mvn versions:set -DnewVersion=5.x.y`
3. `mvn -DperformRelease=true clean package deploy`  
  3.1. su Linux (Ubuntu) senza GUI:  
       `gpg-agent --daemon mvn -Dgpg.executable=gpg2 -DperformRelease=true clean package deploy`
4. Publish the portofino library to NPM (if modified):  
  ```
     cd ui
     npm run publish-lib
  ```
5. Build and test oneclick:  
  5.1. cd oneclick  
  5.2. edit `local.py`  
  5.3. `./oneclick.py`  
  5.4. test app and wizard in `build/`  
6. Review `CHANGELOG.md`
7. Sonatype https://oss.sonatype.org/#stagingRepositories  
  7.1. download demo-tt e check  
  7.2. close & release  
8. commit & tag:
  ```
     git commit -am "Update to version 5.x.y"
     git tag -a 5.x.y -m "Version 5.x.y"
     git push origin 5.x.y
  ```
9. publish to SourceForge:  
  9.1. copy `oneclick/build/portofino-5.x.y.zip` to SourceForge  
  9.2. Generate javadoc (command in pom.xml), zip and publish to SourceForge  
  9.3. `mvn assembly:assembly` and publish `target/portofino-5.x.y-src.zip` to SourceForge  
10. set next snapshot: `mvn versions:set -DnextSnapshot`  

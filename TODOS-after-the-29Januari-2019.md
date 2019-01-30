
1. [MEDIASERVER] instead of settings on-the-fly in wildfly -> write-attribute(name=max-post-size,value=26485760) - find the file and save that file - commmit to github

2. [MEDIASERVER]  Test: upload the largest file in the directory, needs a larger settings for undertow (see value in #1) - use the form to upload files.

3. [VEGADARE] docker-compose-file.yml , JAVA_OPTS is necessary

4. [VEGADARE] , go back to the original database - problems the first time using that db (had to create one from scratch)


For [MEDIASERVER] se the settings for [VEGADARE] , https://github.com/Inkimar/MediaServerClient/wiki/%5BVegadare,-WILDFLY%5D-creating-an-image,-settings-for-posting-large-files
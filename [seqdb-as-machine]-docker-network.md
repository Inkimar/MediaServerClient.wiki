# dina@seqdb-as:~/repos$ docker network ls

* NETWORK ID          NAME                   DRIVER              SCOPE
* 84929fc6716d        bridge                 bridge              local
* 3ed63bcd5495        host                   host                local
* 860b3561ccad        none                   null                local
* 6268ebcbaf1a        proxy-docker_default   bridge              local


# dw-vegadare
dina@seqdb-as:~/repos/dw-vegadare$ docker-compose ps
*       Name                    Command               State                                               Ports                                            
* dw-vegadare_as_1   /tini -- /opt/jboss/wildfl ...   Up      0.0.0.0:9443->443/tcp, 0.0.0.0:8080->8080/tcp, 0.0.0.0:8443->8443/tcp, 0.0.0.0:9990->9990/tcp
* dw-vegadare_db_1   docker-entrypoint.sh mysqld      Up      3306/tcp                                                                                     

# dw-media_docker
dina@seqdb-as:~/repos/dw-media_docker$ docker-compose ps
*            Name                         Command               State                        Ports                      
* dw-media_docker_app_1        /opt/jboss/wildfly/bin/sta ...   Up      0.0.0.0:18080->8080/tcp, 0.0.0.0:19990->9990/tcp
* dw-media_docker_db.media_1   docker-entrypoint.sh mysqld      Up      3306/tcp


# Login to the containers

* docker exec -it dw-vegadare_as_1 bash
* Able to ping its own database : [root@d8ad6ea69c61 wildfly]# ping dw-vegadare_db_1 



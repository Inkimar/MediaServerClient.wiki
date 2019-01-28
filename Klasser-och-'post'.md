package se.nrm.mediaserver.resteasy.util;
filen : FileUploadJSON


Används här: package se.nrm.bio.mediaserver.rs.MediaResourceForm
och här: 
package se.nrm.bio.mediaserver.rs.NewMediaResourceForm


visar 
http://localhost:8080/MediaServerResteasy/
postar till media/load (se submit-knappen)
-> binär-fil

@Path("")
public class MediaResourceForm {

    @POST
    @Path("load")
    @Consumes(MediaType.MULTIPART_FORM_DATA)
    @Produces(MediaType.TEXT_PLAIN)
    public Response createNewFile(@MultipartForm FileUploadForm form) 


-> base64
@Path("")
public class NewMediaResourceForm {

 @POST
    @Path("")
    @Consumes(MediaType.APPLICATION_JSON)
    @Produces(MediaType.APPLICATION_JSON)
    public Response createMedia(FileUploadJSON form) {
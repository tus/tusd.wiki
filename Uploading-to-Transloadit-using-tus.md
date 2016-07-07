> **A small note before you start reading:**
> The tus integration is still now finished and there are some really rough edges at which the entire process may break. So please be aware and feel free to ask us if you have any questions!

## Overview

Historically, Transloadit had only one for uploading files to its server for processing them. This is directly integrated with the creation of the assembly by sending a `POST` request to the `/assemblies` endpoint. Alongside with the access keys and the assembly instructions, the actual files had to be inside this request.

Using the tus protocol for uploading these files, the approach is a bit different. Basically, it is divided into two steps:

1. An assembly is created using the same endpoint as with the "traditional" way but instead of containing the actual files, you only define how many files you want to upload using tus.
2. The files are now uploaded using tus. During its creation you will define the assembly using whose instructions the file will be processed after being completed.

This was the short version, now follows the more comprehensive!

## Creating the assembly

A `POST` request must be sent to the `/assemblies` endpoint. As in the traditional approach (see https://transloadit.com/docs/api-docs/#create-a-new-assembly), its body must be multipart-encoded and must contain the `params` parameter which contains the usual information about authentication and instructions.
However, additionally the **`tus_num_expected_upload_files`** parameter may be included. Its value is the integer number of how many uploads will be performed using the tus protocol.

Following snippet contains an example HTTP request, which wants to perform two tus uploads:

```http
POST /assemblies HTTP/1.1
Host: api2.transloadit.com
Content-Type:multipart/form-data; boundary=----WebKitFormBoundaryIAWBI8vxocZzsG03

------WebKitFormBoundaryIAWBI8vxocZzsG03
Content-Disposition: form-data; name="params"

{"auth":{"key":"XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"},"steps":{"encode":{"robot":"/image/resize"}}}
------WebKitFormBoundaryIAWBI8vxocZzsG03
Content-Disposition: form-data; name="tus_num_expected_upload_files"

2
------WebKitFormBoundaryIAWBI8vxocZzsG03--
```

After we have received a successful response from the server, step #1 is completed and we can move on!

## Uploading using tus

Transloadit is running a tus server (using the tusd software) at the `/resumable` endpoint. To prove, you can send an `OPTIONS` request to `https://api2.transloadit.com/resumable/` and inspect the headers in the response.

In order to tell the server to which assembly a tus upload belongs, you have to add special metadata to the tus creation. In total, there are three values which must be presented in the metadata (if you miss one of them, the upload will silently be dropped without any error but we will probably change this in the future):

* `assembly_id`: The assemblies' ID to which the upload belongs. You can obtain the value from the previous `POST` response
* `filename`: The file's name which will be uploaded in this tus procedure.
* `fieldname`: The equivalent to input field names in HTML forms.

Here's one example, in which are uploading a file called `isaac.png` to the assembly `14b1b490447d11e6aba4756b3e9d3a0d` with a field name of `file-input`:

```http
POST /resumable/ HTTP/1.1
Content-Length:0
Host: api2.transloadit.com
Tus-Resumable: 1.0.0
Upload-Length: 24213
Upload-Metadata: assembly_id MTRiMWI0OTA0NDdkMTFlNmFiYTQ3NTZiM2U5ZDNhMGQ=,filename aXNhYWMucG5n,fieldname ZmlsZS1pbnB1dA==
```

And after that, most of the work is done. What's still to be done is that you have to upload the actual file content to the tus upload URL using the usual procedure using `PATCH` requests.

If one tus upload if finished, Transloadit will automatically process it using the instructions you supplied during the assembly construction, without requiring you to do anything special. Until all tus uploads have been finished the assembly will be in the `ASSEMBLY_UPLOADING` state. If you are trying to add more tus uploads to an assembly than you specified during the assembly creation, it will be silently dropped.
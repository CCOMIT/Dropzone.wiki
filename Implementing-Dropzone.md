### 1. Install NuGet packages
- dropzone
- CCOM.pflanagan.Libraries

   <br/>**If you want SweetAlert2 messages:**
   <br/>https://sweetalert2.github.io/#download

### 2. Add link and script tags
`<link type="text/css" rel="stylesheet" href="~/Scripts/dropzone/dropzone.min.css" />`<br/>
`<link type="text/css" rel="stylesheet" href="~/Content/ccom/ccom-dropzone.css" />`<br/>
`<script type="text/javascript" src="~/Scripts/dropzone/dropzone.min.js"></script>`<br/>
`<script type="text/javascript" src="~/Scripts/ccom/ccom-core.js"></script>`<br/>
`<script type="text/javascript" src="~/Scripts/ccom/ccom-dropzone.js"></script>`

### 3. Add initialization script
    <script type="text/javascript">

        $(document).ready(function() {

            Dropzone.autoDiscover = false;

            // See bottom of ccom-dropzone.js for other options
            var dzOptions = Dropzone.utilities.preConfigure({
                url: $("form").attr("action"),
                autoProcessQueue: false,   // do not upload immediately when file is added
                acceptedFiles: "text/xml,application/xml",
                maxFilesize: @CSO.Utility.FileUpload.MaxUploadFileSizeInMb,
                dictDefaultMessage: "<h3>Drag and drop the FailedLoadReport.xml file here</h3><h5>or click to browse and select the file</h5>",
                addRemoveLinks: false,
                uploadSuccess: function(file, response) {
                    $(".alert-success").children(".content").html(response.message).parent().fadeIn();
                }
            });

            $(".dropzone").dropzone(dzOptions);

        });

    </script>

### 3. Add Dropzone control
    <div class="col-xs-4 col-xs-offset-1">
        <div class="row">
            <div class="col-xs-6 text-right">
                @Html.LabelFor(model => model.Photo, new { @class = "control-label" })
            </div>
            <div class="col-xs-6">
                <div class="dropzone preview-actual-size" id="my-dropzone"></div>   // this is the control
            </div>
        </div>
    </div>

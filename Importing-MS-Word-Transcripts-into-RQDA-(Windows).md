MS Word is a common format used during the transcription phase of a qualitative data analysis project. Below is code for a sample R script that can be used to easily transform the content of such files to a desirable format and then import them into an existing RQDA project.

**NB**: Replace the placeholder *<My-Project.rqda>* with the path to the RQDA project e.g. *C:/Users/Admin/Documents/myproject.rqda*.

```r
invisible(
  lapply(
    c("RSQLite", "RQDAassist"), 
    library, 
    character.only = TRUE, 
    quietly = TRUE
  )
)

local({
  if (!interactive() || .Platform$OS.type != "windows")
    stop("Script only works for interactive sessions on Windows OS")
  
  destdir <-
    choose.dir(caption = "Choose a folder for saving text file transcripts")
  if (is.na(destdir))
    stop("Exiting script as no folder was selected", call. = FALSE)
  
  
  files <-
    choose.files(caption = "Select original MS Word transcript(s)",
                 filters = matrix(c(
                   "Word documents (*.doc,*docx)", "*.doc;*.docx"
                 ), ncol = 2))
  if (!length(files))
    stop("Exiting script as no files were selected", call. = FALSE)
  
  txtfiles <- read_transcript(destdir, files)
  
  tryCatch({
    RQDA::openProject("<My-Project.rqda>", updateGUI = FALSE)
    filelist <- make_FileList(txtfiles)
    RQDA::write.FileList(FileList = filelist)
  },
  error = function(e) {
    stop(e)
  },
  finally = RQDA::closeProject())
  
})

```
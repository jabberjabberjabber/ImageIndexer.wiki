## How It Works

LLMImageIndexer processes images using a combination of local file system operations, database management, and AI-powered analysis. Here's a detailed breakdown of the process:

1. **Image Discovery**: 
   - The tool recursively scans the specified directory (unless the "no crawl" option is set) for supported image file formats.
   - Supported formats include JPEG, PNG, GIF, TIFF, BMP, WEBP, HEIF, and various RAW formats (ARW, CR2, DNG, NEF, ORF, PEF, RAF, RW2, SRW, etc.).
   - If supported files are found in a directory, they will be added to the queue and the number of files added are displayed in the GUI.
   
2. **Metadata Extraction**:
   - ExifTool is used to extract existing metadata from each image file.
   - Extracted fields include XMP:Description, Subject, Keywords, XMP:Identifier, and FileType.

3. **Database Management**:
   - A TinyDB database (filedata.json) is created in the target directory to track processed files.
   - Each file will be checked for 'XMP:Identifier' and 'Status' in metadata to see if it that UUID exists in the database.
   - If the identifier exists in the database and the status is 'Success' file will be marked as an orphan already processed and if the 'Skip files previously processed but not in database' box is checked it will be removed from the queue.
   - If no identifier is found a UUID is generated for it.
   - If the file is in the database it is removed from the queue unless status is 'Failed' and the 'Reprocess failed files' box is checked.

4. **Image Preprocessing**:
   - Image preprocessing and encoding takes place in the [KoboldAPI-Python library](https://github.com/jabberjabberjabber/koboldapi-python).
   - The stored images are not modified. This tool only writes to the image metadata; all processing occurs in memory. 
   - Images are scaled to the largest multiple of 8, 14, 16, or 32 pixels up to a max dimension of 1024 pixels.
   - For RAW images: The tool attempts to extract the embedded JPEG thumbnail. If this is unsuccessful it converts to JPEG.
   - The images are converted to JPEG at quality 95 using RGB and encoded as base64 strings.

5. **LLM Querying**:
   - Communication with the LLM is handled by the [KoboldAPI-Python library](https://github.com/jabberjabberjabber/koboldapi-python) via the KoboldCPP API (default: http://localhost:5001).
   - It determines the instruction prompt template to use by asking for the running model and parsing out the name.
   - It sends a POST request to the /api/v1/generate endpoint with the base64-encoded image as a single item in a list along with an instruction prompt.
   - If the 'caption' box is set it will first send the caption text as an instruction with the image.
   - It will use the main instruction prompt generate keywords for various aspects of the image.
   - If you decide to add captions along with keywords, note that it there will be at least two queries for each image: one for caption and one for keywords, making it take twice as long.

6. **AI Response Processing**:
   - If captions are chosen, the response is cleaned and stored in the XMP:Description metadata field.
   - For keywords, the LLM is expected to return a JSON object with a "Keywords" key containing an array of keyword strings.
   - The tool will attempt to read this and if it cannot be read a series of repairs will be tried to parse the keywords.
   - If JSON repair fails, the tool marks the file status as 'Retry' and tries once more.

7. **Keyword Handling**
   - If it fails a second time it will be marked as 'Failed' and will not be attempted again unless the 'Process failed files' box is checked when the script is run again.
   - The parsed keywords are run through a filter which does the following for each keyword entry:
        1. Splits unhyphenated compound words on internal capitals (GrandCanyon becomes Grand Canyon)
        2. Ensures a total of 2 words or fewer unless middle word is 'and'/'or' ('bread and butter' is allowed but 'bread with butter' is discarded)
        3. Counts a hyphen between alphanumeric chars as two words ('close-up' is counted as if it were 'close up', not 'closeup')
        4. Ensures they do not start with 3 or more digits ('3D' is allowed; '2024' is discarded)
        5. Each word must be 2 or more chars ('3D videos' is allowed; '3 videos' is discarded)
        6. Removes all non-alphanumeric except spaces and valid hyphens ('tall_man' or 'tall.man' becomes 'tall man')
        7. Checks against banned words (The banned words are some words from the prompt that models like to repeat back as keywords)
        8. Returns lowercase result
    - Existing keywords do not get filtered if they are re-added. 

8. **Metadata Update**:
    - The tool updates the image metadata with the new keywords using ExifTool.
    - Unless "Do not make backups" is specified, ExifTool will make a copy of the image and store it as filename.extension_original.
    - Keywords are placed in MWG:Keywords using ExifTool, which determines where to place them (usually XMP:Subject).
    - If the "dry run" option is set, no actual changes are made to the files and the database will not used.

9. **Error Handling and Retries**:
    - If a file fails processing, it is retried once. 
    - When processing fails it is usually because the model does not give back data that can be parsed as keywords, and a second shot will get a valid generation.
    - If a file fails again, it's marked as "failed" in the database, and the failure is reported in the GUI.
    - Failed files can be processed again along with any unprocessed files by checking the appropriate box.

10. **Keyword Post-Processing** 
    - If 'keep' is selected in the Post-processing pulldown, no post processing occurs.
    - If 'dedupe' or 'extend' is selected, then once the keywords have been generated for all the files, the tool will go through and collect every keyword from every image for processing
    - WIP

10. **GUI Feedback**:
    - The GUI provides real-time updates on processing status, including:
      - Number of files processed and remaining.
      - Processing time per image and average processing time.
      - Any errors or warnings encountered.

11. **Options processing**:
	- You may add a custom instruction in the appropriate field. Results will be highly variable and using the default prompt is suggested.
	- If "Don't crawl subdirectories" is checked, only images in the base directory specified will be processed.
	- If "Don't make backups before writing" is checked, ExifTool will not make a backup of the original file named filename.ext_original before modifying.
	- If "Reprocess failed files" is checked, any files that have been marked as "retry" or "failed" along with any unprocessed files will be processed.
	- If "Reprocess ALL files again" is checked, all files will reprocessed again, regardless of previous processing. Note: this will not change the file's UUID or "status" or any of its metadata. If you want to actually reset the database you must delete the "filedata.json" file in the root directory you are processing.
	- If "Pretend mode" is checked, files will be processed according to the options specified as normal, but nothing will be actually written to the file's metadata or the database.
	- If the "Clear existing keywords and write new ones" radio button is selected, keywords that are in the image file's metadata are removed and replaced with the generated ones unless they are in a field that Exiftool does not decide to write to.
	- If the "Add to existing keywords' radio button is selected, any existing keywords in the image file's metadata are added along with the generated ones.
	- The "Pause" button temporarily stops the processing and waits you to unpause it
	- The "Stop" button completely stops the indexing process. If it is started again it will start from the beginning but will only reprocess files unless the appropriate box is checked.


## Troubleshooting

- [See this guide](https://old.reddit.com/r/LocalLLaMA/comments/1f7cdhj/koboldcpp_and_vision_models_a_guide/) for help choosing models and projectors.
- If you encounter issues with ExifTool, ensure it's properly installed and accessible in your system PATH.
- Make sure KoboldCPP is running and the API URL in the GUI matches the KoboldCPP endpoint.
- Check the output area in the GUI for error messages and warnings.
- If you see files being added to the queue and then being removed without being processed, you are running it on already processed files. To re-process them, check 'reprocess all files'.
- If it takes a considerable amount of time, make sure your computer is fast enough. You should have a Mac with unified memory or a dedicated GPU in your system with at least 8GB of VRAM to get decent speeds (up to 10 seconds per image). Without that, your speeds will vary but may take more than a minute per image on older machines!   
- If the output window says it finished but it didn't do anything, make sure the folder you pointed it to exists.
- Make sure you are always using the latest version of KoboldCPP. It gets updated very frequently (multiple times per month).
- If the downloaded model is not to your liking, is too slow, or to big, you can choose any model you like! Find a gguf and matching projector and run koboldcpp.exe and load them and then run llmii-no-kobold.bat
- If you are using your own model and are getting strange results, make sure that the projector matches (Llama-3.1-8b must have a matching Llama-3.1-8b-mmproj with it, for example)
- If you are using your own model and are still getting strange results, make sure that the name of the gguf matches at least partially the name of the base model it was trained on (llava-v1.6-34b.gguf should be named llava-vicuna-v1.6-34b.gguf for example). This is because the prompt templates are chosen automatically using the model's filename! 
- On macOS or Linux, if you get a "permission denied" error when running KoboldCPP, make sure you've made the binary executable with `chmod +x`.
- If you keep getting 'Could not be parsed' errors, make sure that KoboldCpp is loaded and the URL is correct.
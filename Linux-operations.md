HowTo: Open a Tar.gz File In Linux / Unix 
http://www.cyberciti.biz/faq/howto-open-a-tar-gz-file-in-linux-unix/


    tar -zxvf data.tar.gz
 
Where,

    -z : Uncompress the resulting archive with gzip command.
    -x : Extract to disk from the archive.
    -v : Produce verbose output i.e. show progress and file names while extracting files.
    -f data.tar.gz : Read the archive from the specified file called data.tar.gz.

See the linux version 

    more /etc/*-release
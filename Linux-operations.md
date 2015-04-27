HowTo: Open a Tar.gz File In Linux / Unix 

http://www.cyberciti.biz/faq/howto-open-a-tar-gz-file-in-linux-unix/


    tar -zxvf data.tar.gz
 
Where,

    -z : Uncompress the resulting archive with gzip command.
    -x : Extract to disk from the archive.
    -v : Produce verbose output i.e. show progress and file names while extracting files.
    -f data.tar.gz : Read the archive from the specified file called data.tar.gz.

By defaults files will be extracted into the current directory. To change the directory use -C option. In this example, extract files in /data/projects directory:

 
     tar -zxvf data.tar.gz -C /data/projects
 
 
See the linux version 

    more /etc/*-release
For ascii documentation refer [this](https://asciidoctor.org/docs/) page.

# Installation on Windows
Usually Windows will not have ruby installed. Thus first you have to install Ruby:

Download the rubyinstaller under https://rubyinstaller.org/ then execute the file and install it.

Please make sure you check the Option "Add Ruby executable to your path" during installation routine!!! Otherwise Windows cannot call the ruby command!!!



Now open a Windows Command Shell (WIN + type CMD) and install the asciidoctor gem:

`gem install asciidoctor`

`asciidoctor --version`
should show something like:

`Asciidoctor 1.5.5 [http://asciidoctor.org]`
`Runtime Environment (ruby 2.0.0p648 (2015-12-16 revision 53162) [universal.x86_64-darwin16]) (lc:UTF-8 fs:UTF-8 in:- ex:UTF-8)`



# How to convert an adoc file to html
Open a text editor or asciidoc editor of your choice, or use plugins in development tools.

`C:\projects\projectname\docs>gradle asciidoc`

E.g. you have a Use case description like:
Please refer [this](https://prj2.fontysvenlo.org/install_asciidoctor.html#_how_to_convert_an_adoc_file_to_html) for ascii doc code.

# How to convert an adoc file to PDF
Refer [this page](https://asciidoctor.org/docs/asciidoctor-pdf/) to setup it 

Prerequisites: all that’s needed is Ruby (1.9.3 or above)

To Install a native PDF converter for AsciiDoc - Asciidoctor PDF:

`gem install asciidoctor-pdf --pre`

To generate pdf -

`C:\projects\projectname\docs\src\content>asciidoctor-pdf adminguide.ad -a imagesdir=../asset/img`

You should get the file adminguide.pdf in the same directory.
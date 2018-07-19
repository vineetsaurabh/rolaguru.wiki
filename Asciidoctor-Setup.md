# Installation on Windows
Usually Windows will not have ruby installed. Thus first you have to install Ruby:

Download the rubyinstaller under https://rubyinstaller.org/ then execute the file and install it.

Please make sure you check the Option "Add Ruby executable to your path" during installation routine!!! Otherwise Windows cannot call the ruby command!!!


Now open a Windows Command Shell (WIN + type CMD) and install the asciidoctor gem:
{code}
gem install asciidoctor
asciidoctor --version
{code}
should show something like:
{code}
Asciidoctor 1.5.5 [http://asciidoctor.org]
Runtime Environment (ruby 2.0.0p648 (2015-12-16 revision 53162) [universal.x86_64-darwin16]) (lc:UTF-8 fs:UTF-8 in:- ex:UTF-8)
{code}
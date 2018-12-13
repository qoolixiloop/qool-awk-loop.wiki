<h1 align="center"> qool-awk-loop.wiki </h1>
<h2 align="center"> Learn Gnu 'AWK' Programming-Language from example </h2>



### 💖 Welcome Dear Friend!  
> You are visiting the qoolixiloop **AWK Wiki**. Please read on, if you like to find out, how you can profit from it.  
> Enjoy!  
> :sparkles:


### ⏳ TL;DR 
> Usually, **Gnu AWK** is only one of many programming languages Linux professionals use. Especially, if it is used only from time to time, switching to it again is easy, if one either has an eidetic memory or a good example script at one's fingertips. Please click the button below to see the learning objectives of my example script, presented on this web page.  
>
> <details>
> <summary> 📖  show me the learning objective of this web page </summary>
> ⏳
>
> #### What the script is used for and what can be learned from it
>
> For someone searching the internet to find useful AWK code, it might come as a big surprise, that one single AWK scipt is enough to cover everything. Wherever my web search engine led me, I found a myriad of overly smart one-liners, able to solve one narrowly defined problem.  
>
> If there is one single most important take away from this web page, it might be the fact, that Gnu AWK is one of the best high level languages to process files.  
>
> Good, then I would suggest to take a look at the learning objective in the image below. Each line will be a folded subsection in the tutorial, that can be opend to see the source code as well as the output it is generating.

> In order to be able to use the Browser's search functionality, I also added the whole script in text form.  
>
> ![learning objectives][1]
>
> ⏳
> </details>
>


### 📚 The Bash Script
>
> #### A) The Content of the Tutorial
>
> <details>
> <summary>📖  A) show me the content of the tutorial </summary>
> 📚
>
> Each learning objective shown in the image below is one folded subsection in the tutorial. Each subsection contains an image with syntax highlighting as well as its output, or outputs, if it is part of the loop in the READ FILE block. Before we start, I added the following three paragraphs, which  give a good summary of Gnu AWK's main components and architecture.
>
> Being part of the C-family, Gnu AWK has the same flow control structures for branching and looping as all other high level languages. Its main data structure is an associative array, what is known as dictionary in Python, hash map in Java and can even be used like a Matrix in Matlab. Other features are extended Regex, very strong string manipulation tools, calculations with floating point arithmetic, many useful internal variables, user defined functions and two different ways to call shell commands.  
>
> Extremely useful is AWK's architecture with its BEGIN-, READ FILE- and END-blocks. The READ FILE block-has an implicit loop, that reads line by line and file by file of those files given as command line arguments as well as additional files, added to the list of files to be processed within the script. At any moment, in all of the three block types one can read from and write to any readable or writable file, regardless of whether the file was mentioned as a command line argument or not. With `next` and `nextfile` one can interrupt the further processing of one line or one file at any moment. One can also build a memory of already parsed lines or fields, by storing them in variables or in an associative array.  
>
> All of these tools can be used to build any kind of finite state machine, that is needed to process the files. In one of my Bash tutorials, I used AWK to parse Bash scripts and extract help- and documentation information, like module-, function-, or task descriptions. Run with the Bash interpreter, AWK can also easily be fed with Shell variables. In this tutorial here, not the Bash, but the AWK interpreter is called on a file with `.awk` ending and  with the shebang `#!/usr/bin/awk -f`.  
>
> ![learning objectives][1]
> ![script read from write to files][2]
>
> 📚
> </details>
>
>
> #### B) The whole Script in text form
>
> <details>
> <summary>📖  B) show me the whole script in text form </summary>
> 📚
>
> ```awk
> ```
>
> 📚
> </details>


### 🌎 Links
> Please click the button below, if you would like to navigate to another page of this repository.
> <details>
> <summary> 📖 click me to see the links </summary>
> 🌎 
>
> [AWK Code: Scripts to download][301]  
> [AWK Wiki: Home][302]  
> [AWK Wiki: AWK script to learn from example][304]  
> [AWK Wiki: AWK Cheet-Sheet][303]  
>
> 🌎 
> </details>


### 💻 About me
> My name is Roland Benz, I live in Zurich, Switzerland and decided spontaneously to dedicate my time and knowledge to some projects on GitHub. By clicking the button below you will get all the necessary information with respect to hiring and donations.
>
> <details>
> <summary> 📖 please click me ... </summary>
>
> :dizzy:
>
> ##### Hiring and Collaboration
> There is a [personal repository][602] dedicated to hiring and collaboration. If you are located in Switzerland this is the place, where you can find some sort of CV and contact information.
>
> ##### Donations 
> The qoolixiloop repositories will constantly be filled with great content. This service to the general public comes as a huge effort from my side. In case you are a wealthy person or an executive of a big organization, not knowing, where to invest all the money that is pouring in, there is hope on the horizon. Below you will find my lonely and empty bank account, grateful and happy about any kind of attention. 
>
> :dizzy:
>
> <details>
> <summary> 📖 show details for a bank transfer </summary>
>
> :dizzy:
>
> Details for a bank transfer to my account   
> Informations pour un virement bancaire sur mon compte   
> Detalles para una transferencia bancaria a mi cuenta   
> Angaben für eine Überweisungen auf mein Konto   
>
> | :dizzy:                  | Details / Information / Detalles / Angaben  
> | :--------------------------- | :--------------------------------------- |   
> BIC (SWIFT-Code) of my bank | POFICHBEXXX   
> BIC (SWIFT-Code) de ma banque | POFICHBEXXX   
> BIC (SWIFT-Code) de mi banco | POFICHBEXXX 
> BIC (SWIFT-Code) meiner Bank |	POFICHBEXXX   
> :dizzy: | :dizzy: |
> Name/Adresse of my bank |  PostFinance AG, Mingerstrasse 20, 3030 Bern, Switzerland   
> Nom et adresse de ma banque | PostFinance AG, Mingerstrasse 20, 3030 Bern, Suisse   
> Nombre y dirección de mi banco | PostFinance AG, Mingerstrasse 20, 3030 Bern, Suiza  
> Name/Adresse meiner Bank |  PostFinance AG, Mingerstrasse 20, 3030 Bern, Schweiz   
> :dizzy: | :dizzy: |
> My account number (IBAN)   |  CH08 0900 0000 8007 4635 1   
> Mon numéro de compte |  CH08 0900 0000 8007 4635 1   
> Mi número de cuenta |  CH08 9000 0000 8007 4635 1   
> Meine Kontonummer (IBAN)   |  CH08 0900 0000 8007 4635 1   
> :dizzy: | :dizzy: |
> My name and address | Roland Benz, Felsber 2, 8052 Zurich, Switzerland   
> Mon nom et adresse  | Roland Benz, Felsber 2, 8052 Zurich, Suisse   
> Mi nombre y dirección | Roland Benz, Felsberg 2, 8052 Zurich, Suiza   
> Mein Name und Adresse  | Roland Benz, Felsberg 2, 8052 Zürich, Schweiz	 
>
> :dizzy:
> </details>
>
> </details>

<p align="center">
<a href="https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=ZJSNJNBGL8MVE&source=url" target="_blank">
  <img src="https://www.paypalobjects.com/en_US/CH/i/btn/btn_donateCC_LG.gif"/>
</a>  
</p>

------------------------
qoolixiloop, 12. Dec. 2018  




[//]: # (links only needed for 'qool-tmux-loop.wiki')

[100001]: pictures/C1.png
[100002]: pictures/C2.png
[100003]: pictures/C3.png
[100101]: pictures/CI.1.png
[102010]: pictures/CII.1(0).png
[102020]: pictures/CII.2(0).png
[102030]: pictures/CII.3(0).png
[102040]: pictures/CII.4(0).png
[102050]: pictures/CII.5(0).png
[102060]: pictures/CII.6(0).png
[102070]: pictures/CII.7(0).png
[102080]: pictures/CII.8(0).png
[102090]: pictures/CII.9(0).png
[102100]: pictures/CII.10(0).png
[102110]: pictures/CII.11(0).png
[102120]: pictures/CII.12(0).png
[102130]: pictures/CII.13(0).png
[102130]: pictures/CII.14(0).png
[102150]: pictures/CII.15(0).png
[102160]: pictures/CII.16(0).png
[102170]: pictures/CII.17(0).png
[102180]: pictures/CII.18(0).png
[102190]: pictures/CII.19(0).png
[102200]: pictures/CII.20(0).png
[102210]: pictures/CII.21(0).png
[102220]: pictures/CII.22(0).png
[102230]: pictures/CII.23(0).png
[103010]: pictures/CIII.1(0).png
[103020]: pictures/CIII.2(0).png
[103030]: pictures/CIII.3(0).png
[103040]: pictures/CIII.4(0).png
[103050]: pictures/CIII.5(0).png
[103060]: pictures/CIII.6(0).png
[103070]: pictures/CIII.7(0).png
[103080]: pictures/CIII.8(0).png
[103090]: pictures/CIII.9(0).png
[103100]: pictures/CIII.10(0).png
[103110]: pictures/CIII.11(0).png
[104010]: pictures/CIV.1(0).png
[104020]: pictures/CIV.2(0).png
[104030]: pictures/CIV.3(0).png
[105010]: pictures/CV.1(0).png
[105020]: pictures/CV.2(0).png


[//]: # (github.com links of 'Code: README.md' and 'Wiki: Home.md')

[101]: https://github.com/qoolixiloop/qool-helloworld-loop "qool-helloworld-loop"
[102]: https://github.com/qoolixiloop/qool-helloworld-loop/wiki "qool-helloworld-loop.wiki"
[201]: https://github.com/qoolixiloop/qool-angular2-loop "qool-angular2-loop"
[202]: https://github.com/qoolixiloop/qool-angular2-loop/wiki "qool-angular2-loop.wiki"
[301]: https://github.com/qoolixiloop/qool-awk-loop "qool-awk-loop"
[302]: https://github.com/qoolixiloop/qool-awk-loop/wiki "wikiqool-awk-loop.wiki"
[401]: https://github.com/qoolixiloop/qool-bash-loop "qool-bash-loop"
[402]: https://github.com/qoolixiloop/qool-bash-loop/wiki "wikiqool-bash-loop.wiki"
[501]: https://github.com/qoolixiloop/qool-c-loop "qool-c-loop"
[502]: https://github.com/qoolixiloop/qool-c-loop/wiki "qool-c-loop/wiki"
[601]: https://github.com/qoolixiloop/qool-cv-loop "qool-cv-loop"
[602]: https://github.com/qoolixiloop/qool-cv-loop/wiki "qool-cv-loop/wiki"
[701]: https://github.com/qoolixiloop/qool-git-loop "qool-git-loop"
[702]: https://github.com/qoolixiloop/qool-git-loop/wiki "qool-git-loop/wiki"
[801]: https://github.com/qoolixiloop/qool-java-loop "qool-java-loop"
[802]: https://github.com/qoolixiloop/qool-java-loop/wiki "qool-java-loop/wiki"
[901]: https://github.com/qoolixiloop/qool-linux-loop "qool-linux-loop"
[902]: https://github.com/qoolixiloop/qool-linux-loop/wiki "qool-linux-loop/wiki"
[1001]: https://github.com/qoolixiloop/qool-markdown-loop "qool-markdown-loop"
[1002]: https://github.com/qoolixiloop/qool-markdown-loop/wiki "qool-markdown-loop/wiki"
[1101]: https://github.com/qoolixiloop/qool-python-loop "qool-python-loop"
[1102]: https://github.com/qoolixiloop/qool-python-loop/wiki "qool-python-loop/wiki"
[1201]: https://github.com/qoolixiloop/qool-springboot-loop "qool-springboot-loop"
[1202]: https://github.com/qoolixiloop/qool-springboot-loop/wiki "qool-springboot-loop/wiki"
[1301]: https://github.com/qoolixiloop/qool-tmux-loop "qool-tmux-loop"
[1302]: https://github.com/qoolixiloop/qool-tmux-loop/wiki "qool-tmux-loop/wiki"
[1401]: https://github.com/qoolixiloop/qool-vim-loop "qool-vim-loop"
[1402]: https://github.com/qoolixiloop/qool-vim-loop/wiki "qool-vim-loop/wiki"
[1501]: https://github.com/qoolixiloop/qool-.vimrc-loop "qool-.vimrc-loop"
[1502]: https://github.com/qoolixiloop/qool-.vimrc-loop/wiki "qool-.vimrc-loop/wiki"


[//]: # (github.com links of all other 'Wiki: pages.md')

[303]: https://github.com/qoolixiloop/qool-awk-loop/wiki/awk-cheet-sheet
[304]: https://github.com/qoolixiloop/qool-awk-loop/wiki/big-awk-script-to-learn-from-example
[403]: https://github.com/qoolixiloop/qool-bash-loop/wiki/bash-script-to-learn-from-example
[404]: https://github.com/qoolixiloop/qool-bash-loop/wiki/bash-script-template
[405]: https://github.com/qoolixiloop/qool-bash-loop/wiki/bash-scripting-cheetsheet
[406]: https://github.com/qoolixiloop/qool-bash-loop/wiki/bash-scripting-reference-cards
[703]: https://github.com/qoolixiloop/qool-git-loop/wiki/a-.gitignore-template
[704]: https://github.com/qoolixiloop/qool-git-loop/wiki/commands-and-graphical-representation
[903]: https://github.com/qoolixiloop/qool-linux-loop/wiki/sed-in-a-nutshell
[904]: https://github.com/qoolixiloop/qool-linux-loop/wiki/bash-script-with-sed-to-learn-from-example
[905]: https://github.com/qoolixiloop/qool-linux-loop/wiki/grep-in-a-nutshell
[906]: https://github.com/qoolixiloop/qool-linux-loop/wiki/bash-script-with-grep-to-learn-from-example
[907]: https://github.com/qoolixiloop/qool-linux-loop/wiki/cut-in-a-nutshell
[1003]: https://github.com/qoolixiloop/qool-markdown-loop/wiki/browser-navigation-with-grip-running
[1004]: https://github.com/qoolixiloop/qool-markdown-loop/wiki/add-paypal-button
[1005]: https://github.com/qoolixiloop/qool-markdown-loop/wiki/add-images
[1303]: https://github.com/qoolixiloop/qool-tmux-loop/wiki/pair-programming-with-tmate
[1304]: https://github.com/qoolixiloop/qool-tmux-loop/wiki/tmux-cheet-sheet
[1305]: https://github.com/qoolixiloop/qool-tmux-loop/wiki/tmux-start-up-script
[1503]: https://github.com/qoolixiloop/qool-.vimrc-loop/wiki/My-.vimrc-configruation-file-explained-in-detail



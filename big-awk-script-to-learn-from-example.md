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
> <summary> 📖  show me the learning objectives of this web page </summary>
> ⏳
>
> #### What the script is used for and what can be learned from it
> For someone, who is usually browsing the internet to find useful AWK code, it might come as a big surprise, that one single AWK scipt is enough to cover everything, this language has to offer. Wherever my web search engine led me, I found a myriad of overly smart one-liners, able to solve one narrowly defined problem.  
>
> If there is one single most important take away from this web page, it might be the fact, that Gnu AWK is one of the, if not THE, best high level languages to process files.  
>
> Good, then I would suggest to take a look at the learning objectives in the image of the next section [The GNU AWK Tutorial][1], subsection [A) The Content of this Tutorial][2]. Each line will be a folded subsection of subsection [B) The AWK Script][3], that can be opend, to see the source code as well as the output it is generating.  
>
> In order to be able to use the Browser's search functionality, I also added a subsection [C) The whole AWK Script in text form][4].  
>
> ⏳
> </details>
>


### 📚 The GNU AWK Tutorial
>
> #### A) The Content of this Tutorial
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
> ![learning objectives][100001]
> ![learning objectives][100002]
> ![learning objectives][100003]
>
> 📚
> </details>
>
>
> #### B) The AWK Script
>
> <details>
> <summary>📖  B) please click to open the tutorial  </summary>
> 📚
>
>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌑
>
> ![a][100001] pictures/C1.png
> ![a][100002] pictures/C2.png
> ![a][100003] pictures/C3.png
>
> 🌑
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌑
>
> ![a][100101] pictures/CI.1.png
>
> 🌑
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌒
>
> ![a][102010] pictures/CII.1(0).png
> ![a][192010] pictures/II.1(0).png
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌒
>
> ![a][102020] pictures/CII.2(0).png
> ![a][192020] pictures/II.2(0).png
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌒
>
> ![a][102030] pictures/CII.3(0).png
> ![a][192030] pictures/II.3(0).png
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌒
>
> ![a][102040] pictures/CII.4(0).png
> ![a][192040] pictures/II.4(0).png
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌒
>
> ![a][102050] pictures/CII.5(0).png
> ![a][192050] pictures/II.5(0).png
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌒
>
> ![a][102060] pictures/CII.6(0).png
> ![a][192060] pictures/II.6(0).png
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌒
>
> ![a][102070] pictures/CII.7(0).png
> ![a][192070] pictures/II.7(0).png
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌒
>
> ![a][102080] pictures/CII.8(0).png
> ![a][192080] pictures/II.8(0).png
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌒
>
> ![a][102090] pictures/CII.9(0).png
> ![a][192090] pictures/II.9(0).png
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌒
>
> ![a][102100] pictures/CII.10(0).png
> ![a][192100] pictures/II.10(0).png
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌒
>
> ![a][102110] pictures/CII.11(0).png
> ![a][192110] pictures/II.11(0).png
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌒
>
> ![a][102120] pictures/CII.12(0).png
> ![a][192120] pictures/II.12(0).png
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌒
>
> ![a][102130] pictures/CII.13(0).png
> ![a][192130] pictures/II.13(0).png
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌒
>
> ![a][102140] pictures/CII.14(0).png
> ![a][192140] pictures/II.14(0).png
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌒
>
> ![a][102150] pictures/CII.15(0).png
> ![a][192150] pictures/II.15(0).png
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌒
>
> ![a][102160] pictures/CII.16(0).png
> ![a][192160] pictures/II.16(0).png
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌒
>
> ![a][102170] pictures/CII.17(0).png
> ![a][192170] pictures/II.17(0).png
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌒
>
> ![a][102180] pictures/CII.18(0).png
> ![a][192180] pictures/II.18(0).png
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌒
>
> ![a][102190] pictures/CII.19(0).png
> ![a][192190] pictures/II.19(0).png
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌒
>
> ![a][102200] pictures/CII.20(0).png
> ![a][192200] pictures/II.20(0).png
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌒
>
> ![a][102210] pictures/CII.21(0).png
> ![a][192210] pictures/II.21(0).png
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌒
>
> ![a][102220] pictures/CII.22(0).png
> ![a][192220] pictures/II.22(0).png
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌒
>
> ![a][102230] pictures/CII.23(0).png
> ![a][192230] pictures/II.23(0).png
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌕
>
> ![a][103010] pictures/CIII.1(0).png
> ![a][193010] pictures/III.1(0).png
> ![a][193011] pictures/III.1(1).png
> ![a][193012] pictures/III.1(2).png
> ![a][193013] pictures/III.1(3).png
> ![a][193014] pictures/III.1(4).png
> ![a][193015] pictures/III.1(5).png
> ![a][193016] pictures/III.1(6).png
> ![a][193017] pictures/III.1(7).png
>
> 🌕
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌕
>
> ![a][103020] pictures/CIII.2(0).png
> ![a][193020] pictures/III.2(0).png
> ![a][193021] pictures/III.2(1).png
> ![a][193022] pictures/III.2(2).png
> ![a][193023] pictures/III.2(3).png
> ![a][193024] pictures/III.2(4).png
> ![a][193025] pictures/III.2(5).png
> ![a][193026] pictures/III.2(6).png
> ![a][193027] pictures/III.2(7).png
>
> 🌕
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌕
>
> ![a][103030] pictures/CIII.3(0).png
> ![a][193031] pictures/III.3(1).png
> ![a][193032] pictures/III.3(2).png
> ![a][193033] pictures/III.3(3).png
> ![a][193035] pictures/III.3(5).png
> ![a][193036] pictures/III.3(6).png
> ![a][193037] pictures/III.3(7).png
>
> 🌕
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌕
>
> ![a][103040] pictures/CIII.4(0).png
> ![a][193041] pictures/III.4(1).png
> ![a][193042] pictures/III.4(2).png
> ![a][193043] pictures/III.4(3).png
> ![a][193046] pictures/III.4(6).png
> ![a][193047] pictures/III.4(7).png
>
> 🌕
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌕
>
> ![a][103050] pictures/CIII.5(0).png
> ![a][193051] pictures/III.5(1).png
> ![a][193052] pictures/III.5(2).png
> ![a][193053] pictures/III.5(3).png
> ![a][193056] pictures/III.5(6).png
>
> 🌕
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌕
>
> ![a][103060] pictures/CIII.6(0).png
> ![a][193061] pictures/III.6(1).png
> ![a][193062] pictures/III.6(2).png
> ![a][193063] pictures/III.6(3).png
> ![a][193066] pictures/III.6(6).png
>
> 🌕
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌕
>
> ![a][103070] pictures/CIII.7(0).png
> ![a][193071] pictures/III.7(1).png
> ![a][193072] pictures/III.7(2).png
> ![a][193073] pictures/III.7(3).png
> ![a][193076] pictures/III.7(6).png
>
> 🌕
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌕
>
> ![a][103080] pictures/CIII.8(0).png
> ![a][193081] pictures/III.8(1).png
> ![a][193082] pictures/III.8(2).png
> ![a][193083] pictures/III.8(3).png
> ![a][193086] pictures/III.8(6).png
>
> 🌕
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌕
>
> ![a][103090] pictures/CIII.9(0).png
> ![a][193091] pictures/III.9(1).png
> ![a][193092] pictures/III.9(2).png
> ![a][193093] pictures/III.9(3).png
> ![a][193096] pictures/III.9(6).png
>
> 🌕
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌕
>
> ![a][103100] pictures/CIII.10(0).png
> ![a][193101] pictures/III.10(1).png
> ![a][193102] pictures/III.10(2).png
> ![a][193103] pictures/III.10(3).png
> ![a][193106] pictures/III.10(6).png
>
> 🌕
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌕
>
> ![a][103110] pictures/CIII.11(0).png
> ![a][193111] pictures/III.11(1).png
> ![a][193112] pictures/III.11(2).png
> ![a][193113] pictures/III.11(3).png
> ![a][193116] pictures/III.11(6).png
>
> 🌕
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌕
>
> ![a][104010] pictures/CIV.1(0).png
> ![a][194011] pictures/IV.1(1).png
> ![a][194012] pictures/IV.1(2).png
> ![a][194013] pictures/IV.1(3).png
> ![a][194016] pictures/IV.1(6).png
>
> 🌕
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌕
>
> ![a][104020] pictures/CIV.2(0).png
> ![a][194021] pictures/IV.2(1).png
> ![a][194022] pictures/IV.2(2).png
> ![a][194023] pictures/IV.2(3).png
> ![a][194026] pictures/IV.2(6).png
>
> 🌕
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌕
>
> ![a][104030] pictures/CIV.3(0).png
> ![a][194031] pictures/IV.3(1).png
> ![a][194032] pictures/IV.3(2).png
> ![a][194033] pictures/IV.3(3).png
> ![a][194036] pictures/IV.3(6).png
>
> 🌕
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌘
>
> ![a][105010] pictures/CV.1(0).png
> ![a][195017] pictures/V.1(7).png
>
> 🌘
> </details>
>
>
> <details>
> <summary>📖  B) abc  </summary>
> 🌘
>
> ![a][105020] pictures/CV.2(0).png
> ![a][195027] pictures/V.2(7).png
>
> 🌘
> </details>
>
>
>
>
>
>
>
> 📚
> </details>
>
> #### C) The whole AWK Script in text form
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

[1]: the-gnu-awk-tutorial
[2]: the-content-of-this-tutorial
[3]: the-awk-script
[4]: the-whole-awk-script-in-text-form

[100001]: pictures/C1.png
[100002]: pictures/C2.png
[100003]: pictures/C3.png
[100101]: pictures/CI_1.png
[102010]: pictures/CII_1(0).png
[192010]: pictures/II_1(0).png
[102020]: pictures/CII_2(0).png
[192020]: pictures/II_2(0).png
[102030]: pictures/CII_3(0).png
[192030]: pictures/II_3(0).png
[102040]: pictures/CII_4(0).png
[192040]: pictures/II_4(0).png
[102050]: pictures/CII_5(0).png
[192050]: pictures/II_5(0).png
[102060]: pictures/CII_6(0).png
[192060]: pictures/II_6(0).png
[102070]: pictures/CII_7(0).png
[192070]: pictures/II_7(0).png
[102080]: pictures/CII_8(0).png
[192080]: pictures/II_8(0).png
[102090]: pictures/CII_9(0).png
[192090]: pictures/II_9(0).png
[102100]: pictures/CII_10(0).png
[192100]: pictures/II_10(0).png
[102110]: pictures/CII_11(0).png
[192110]: pictures/II_11(0).png
[102120]: pictures/CII_12(0).png
[192120]: pictures/II_12(0).png
[102130]: pictures/CII_13(0).png
[192130]: pictures/II_13(0).png
[102140]: pictures/CII_14(0).png
[192140]: pictures/II_14(0).png
[102150]: pictures/CII_15(0).png
[192150]: pictures/II_15(0).png
[102160]: pictures/CII_16(0).png
[192160]: pictures/II_16(0).png
[102170]: pictures/CII_17(0).png
[192170]: pictures/II_17(0).png
[102180]: pictures/CII_18(0).png
[192180]: pictures/II_18(0).png
[102190]: pictures/CII_19(0).png
[192190]: pictures/II_19(0).png
[102200]: pictures/CII_20(0).png
[192200]: pictures/II_20(0).png
[102210]: pictures/CII_21(0).png
[192210]: pictures/II_21(0).png
[102220]: pictures/CII_22(0).png
[192220]: pictures/II_22(0).png
[102230]: pictures/CII_23(0).png
[192230]: pictures/II_23(0).png
[103010]: pictures/CIII_1(0).png
[193010]: pictures/III_1(0).png
[193011]: pictures/III_1(1).png
[193012]: pictures/III_1(2).png
[193013]: pictures/III_1(3).png
[193014]: pictures/III_1(4).png
[193015]: pictures/III_1(5).png
[193016]: pictures/III_1(6).png
[193017]: pictures/III_1(7).png
[103020]: pictures/CIII_2(0).png
[193020]: pictures/III_2(0).png
[193021]: pictures/III_2(1).png
[193022]: pictures/III_2(2).png
[193023]: pictures/III_2(3).png
[193024]: pictures/III_2(4).png
[193025]: pictures/III_2(5).png
[193026]: pictures/III_2(6).png
[193027]: pictures/III_2(7).png
[103030]: pictures/CIII_3(0).png
[193031]: pictures/III_3(1).png
[193032]: pictures/III_3(2).png
[193033]: pictures/III_3(3).png
[193035]: pictures/III_3(5).png
[193036]: pictures/III_3(6).png
[193037]: pictures/III_3(7).png
[103040]: pictures/CIII_4(0).png
[193041]: pictures/III_4(1).png
[193042]: pictures/III_4(2).png
[193043]: pictures/III_4(3).png
[193046]: pictures/III_4(6).png
[193047]: pictures/III_4(7).png
[103050]: pictures/CIII_5(0).png
[193051]: pictures/III_5(1).png
[193052]: pictures/III_5(2).png
[193053]: pictures/III_5(3).png
[193056]: pictures/III_5(6).png
[103060]: pictures/CIII_6(0).png
[193061]: pictures/III_6(1).png
[193062]: pictures/III_6(2).png
[193063]: pictures/III_6(3).png
[193066]: pictures/III_6(6).png
[103070]: pictures/CIII_7(0).png
[193071]: pictures/III_7(1).png
[193072]: pictures/III_7(2).png
[193073]: pictures/III_7(3).png
[193076]: pictures/III_7(6).png
[103080]: pictures/CIII_8(0).png
[193081]: pictures/III_8(1).png
[193082]: pictures/III_8(2).png
[193083]: pictures/III_8(3).png
[193086]: pictures/III_8(6).png
[103090]: pictures/CIII_9(0).png
[193091]: pictures/III_9(1).png
[193092]: pictures/III_9(2).png
[193093]: pictures/III_9(3).png
[193096]: pictures/III_9(6).png
[103100]: pictures/CIII_10(0).png
[193101]: pictures/III_10(1).png
[193102]: pictures/III_10(2).png
[193103]: pictures/III_10(3).png
[193106]: pictures/III_10(6).png
[103110]: pictures/CIII_11(0).png
[193111]: pictures/III_11(1).png
[193112]: pictures/III_11(2).png
[193113]: pictures/III_11(3).png
[193116]: pictures/III_11(6).png
[104010]: pictures/CIV_1(0).png
[194011]: pictures/IV_1(1).png
[194012]: pictures/IV_1(2).png
[194013]: pictures/IV_1(3).png
[194016]: pictures/IV_1(6).png
[104020]: pictures/CIV_2(0).png
[194021]: pictures/IV_2(1).png
[194022]: pictures/IV_2(2).png
[194023]: pictures/IV_2(3).png
[194026]: pictures/IV_2(6).png
[104030]: pictures/CIV_3(0).png
[194031]: pictures/IV_3(1).png
[194032]: pictures/IV_3(2).png
[194033]: pictures/IV_3(3).png
[194036]: pictures/IV_3(6).png
[105010]: pictures/CV_1(0).png
[195017]: pictures/V_1(7).png
[105020]: pictures/CV_2(0).png
[195027]: pictures/V_2(7).png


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



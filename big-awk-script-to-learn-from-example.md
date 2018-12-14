<h1 align="center"> qool-awk-loop.wiki </h1>
<h2 align="center"> Learn Gnu 'AWK' Programming-Language from example </h2>


### 💖 Welcome Dear Friend!  
> You are visiting the qoolixiloop **AWK Wiki**. Please read on, if you like to find out, how you can profit from it.  
> Enjoy!  
> :sparkles:


### ⏳ TL;DR 
> Usually, **Gnu AWK** is only one of many programming languages Linux professionals work with. Especially, if only used from time to time, switching to it again is easy, if one either has an eidetic memory or a good example script at one's fingertips. Either way, you might be interested to see the learning objectives of my example script, presented on this web page.  
>
> <details>
> <summary> 📖  show me the learning objectives of this web page </summary>
> ⏳
>
> #### What the AWK script is used for and what can be learned from it
> For someone, who is usually browsing the internet to find useful AWK code, it might come as a big surprise, that one single AWK script is enough to cover nearly everything, this language has to offer. Wherever my web search engine led me in my quest for answers, I found a myriad of overly smart one-liners, able to solve one narrowly defined problem.  
>
> If there is one single most important take away from this web page, it might be the fact, that Gnu AWK is one of the, if not THE, best high level languages to process files. That being said, I assume you are already curious to find out more about AWK.  
>
> I would therefore suggest to take a look at the topics in the next section [The GNU AWK Tutorial][1], subsection [A) The Content of this Tutorial][2]. The main part of the tutorial is in [B) The AWK Script][3] and has the exact same structure, as the AWK code I see in my Vim IDE. Each block of code is in a folded subsection, that can be opened. By clicking a button, a nice syntax highlighted image of the source code appears as well as the outputs it is generating.  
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
> Each topic or learning objective shown in the images below is one folded subsection in the tutorial. Each subsection contains an image with syntax highlighting as well as its output, or outputs, if it is part of the loop in the READ FILE block. Before you start, I suggest you read the following three paragraphs, which  give a good summary of Gnu AWK's main components and architecture.  
>
> Being part of the C-family, Gnu AWK has the same flow control structures for branching and looping as all other high level languages. Its main data structure is an associative array, what is known as dictionary in Python, hash map in Java and can even be used like a Matrix in Matlab. Other features are extended Regex, very strong string manipulation tools, calculations with floating point arithmetic, many useful internal variables, user defined functions and two different ways to call shell commands.  
>
> Extremely useful is AWK's architecture with its BEGIN-, READ FILE- and END-blocks. The READ FILE block-has an implicit loop, that reads line by line and file by file of those files given as command line arguments as well as additional files, added to the list of files to be processed within the script. At any moment, in all of the three block types one can read from and write to any readable or writable file, regardless of whether the file was mentioned as a command line argument or not. With `next` and `nextfile` one can interrupt the further processing of one line or one file at any moment. One can also build a memory of already parsed lines or fields, by storing them in variables or in an associative array.  
>
> All of these tools can be used to build any kind of finite state machine, that is needed to process the files. In one of my Bash tutorials, I used AWK to parse Bash scripts and extract help- and documentation information, like module-, function-, or task descriptions. Run with the Bash interpreter, AWK can also easily be fed with Shell variables. In this tutorial here, not the Bash, but the AWK interpreter is called on a file with `.awk` ending and  with the shebang `#!/usr/bin/awk -f`.  
>
> ![table of contents][100001]  
> ![table of contents][100002]  
> ![table of contents][100003]  
> ![table of contents][100004]  
> ![table of contents][100005]  
> ![table of contents][100006]  
>
> The next subsection [B) THE AWK Script][3] is the main part of this tutorial, in which the code and its outputs are presented.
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
> *Script's Table of Content*  
> <details>
> <summary>📖  B) Block descriptions and and its contents  </summary>
> 🌑
>
> These are the first lines of the script. On line 5, it shows how I called the script from a shell command line, in order to produce the outputs presented in the next subsection.  
>
> ![learning objectives][100001]  
>
> AWK allows to define own functions. This first block contains one simple example covering the essentials one needs to know, to be able to write own functions.  
>
> ![learning objectives][100002]  
>
> The BEGIN block is a multi purpose block, without the implicit loop over the lines of the files, which is a specialty of the READ FILE blocks, shown in the subsequent images. But that does not mean, there is anything one cannot do inside the BEGIN block. In fact, this part of AWK's architecture behaves much like a script in Python, Bash, or VBA. It can be used for all the tasks listed in the image below and demonstrated in the next subsection.  
>
> ![learning objectives][100003]  
>
> This block, which I termed READ FILE block 1, is an AWK speciality. It has an implicit loop over all lines of the file. Even though, by default, a line is what ends with a newline `\n`, this can easily be changed, by changing the value of the record separator 'RS`. The image below shows the topics covered by this block.  
>
> ![learning objectives][100004]  
>
> The purpose of this additional READ FILE block 2 is mainly to demonstrate, that the loop does not make halt at the end of the first READ FILE block. In fact, to nicely structure the code, one can add as many as needed. The image below shows the tasks I placed into this block.  
>
> ![learning objectives][100005]  
>
> The END block is executed directly after the loop within the READ FILE blocks is completed or the loop is terminated before reading all lines or all files. Since one of the main purposes of AWK is to parse huge log files and extract infomation into human readable reports, the END block can, e.g., be used to add a footer or some summary information.  
>
> ![learning objectives][100006]  
>
> 🌑
> </details>
>
>
> *Function Definitions*  
> <details>
> <summary>📖  B-I.1) User defined function `myfunc()` </summary>
> 🌑
> 
> This is the place, where user defined functions can be defined. The function below just takes some arguments prints them and returns a message.  
>
> ![a][100101]
>
> 🌑
> </details>
>
>
> *start of BEGIN block*  
> ### BEGIN {  
> <details>
> <summary>📖  B-II.1) Print some header message   </summary>
> 🌒
>
> Nothing special here, just some header message. The output image shows the command I used to start the script.  
>
> ![a][102010]  
>
> *output:*  
> ![a][192010]  
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B-II.2) Call an external command without control over output </summary>
> 🌒
>
> The built-in `system()` function is one way to call shell commands. In this case the output of the `date` command is printed into the shell.  
>
> ![a][102020]  
>
> *output:*  
> ![a][192020]  
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B-II.3) Call an external command with control over output </summary>
> 🌒
>
> The pattern `cmd | getline out` executes whatever shell command is assigned to the `cmd` variable and the shell command output is written into variable `out`. Up to now, there is no printing into the shell. This happens in line 87 with the printf command.  
>
> ![a][102030]  
>
> *output:*  
> ![a][192030]  
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B-II.4) Print the command line arguments `-v arg=` </summary>
> 🌒
>
> This piece of code is less about printing, but to show how command line arguments, passed to the script with the `-v` option, can be accessed. These arguments are only accessible within the BEGIN block, but can of course be assigned to a variable, that has global scope.  
>
> ![a][102040]  
>
> *output:*  
> ![a][192040]  
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B-II.5) Print the command line arguments `arg` </summary>
> 🌒
>
> The internal variable `ARGV[]` holds the file names passed to the script with the command line call. As you saw in subsection B-II.1 I only passed one input file name to the script. `ARGV[0]` holds `awk` and subsequent indices hold the file names. Internal variable `ARGC` holds the number of elements in `ARGV[]`. As we will see later, as `ARGV[]` and `ARGC` are writable, i.e., one can easily add additional file names to it. Each file name in `ARGV[]` will later be read line by line, in what I called the READ FILE block.  
>
> ![a][102050]  
>
> *output:*  
> ![a][192050]  
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B-II.6) Make a calculation </summary>
> 🌒
>
> This shows that AWK also can be used as a calculator. It is equipped with all the basic arithmetic operators and can perform floating point arithmetic.  
>
> ![a][102060]  
>
> *output:*  
> ![a][192060]  
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B-II.7) Make another caluculation </summary>
> 🌒
>
> AWK also provides a few trigonometric functions and the square root.  
>
> ![a][102070]  
>
> *output:*  
> ![a][192070]  
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B-II.8) Make a substring with `substr` </summary>
> 🌒
>
> To cut a string out of a bigger string, we can use the substr() function. In the example below 6 characters are cut out, starting from character 18.  
>
> ![a][102080]  
>
> *output:*  
> ![a][192080]  
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B-II.9) Split a string into an associative array  </summary>
> 🌒
>
> The regex below is used to describe the delimiter as one or more semicolons followed by zero or more spaces. Passed together with the string into the split() function, cuts the string into pieces and assigns them to an associative array, called dict. Line 123 shows, how to loop through an array and the output shows the resulting `key:value` pairs printed in line 124.  
>
> ![a][102090]  
>
> *output:*  
> ![a][192090]  
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B-II.10) Check if Regex does match a string or vice versa </summary>
> 🌒
>
> The `match()` function is one of many ways to apply a regex to a string. The function output is shown in the two internal variables `RSTART and RLENGTH`.  
>
> ![a][102100]  
>
> *output:*  
> ![a][192100]  
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B-II.11) Make an associative array </summary>
> 🌒
>
> The example below shows how to assign `key:value` pairs to an associative array. You probably may wonder, why the output shows a size of 19 and not 19.76. The value is stored correctly as foating point number, but the printf() function converts it to the chosen output format. `%s` for string `%d` for integer, `%f` for floats or doubles and some more like e.g. date.  
>
> ![a][102110]  
>
> *output:*  
> ![a][192110]  
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B-II.12) Print if key is in associative array </summary>
> 🌒
>
> This example shows, how to check, whether a key exists.  
>
> ![a][102120]  
>
> *output:*  
> ![a][192120]  
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B-II.13) Make a multi-dimensional array  </summary>
> 🌒
>
> The variable `mat[1][1]` looks like a matrix in Matlab. But it is the same associative array we saw earlier, just in another dress. `var[1][1][1]` would also work. What is stored as key would be the string `1 SUBSEP 1 SUBSEP 1`, where `SEBSEP` is the internal variable that holds the separator. The default separator is \034.  
>
> ![a][102130]  
>
> *output:*  
> ![a][192130]  
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B-II.14) Call user defined function `myfunc()` </summary>
> 🌒
>
> In subsection B-I.1 the function was defined, and the image below shows how to call it, and also get a return value.  
>
> User defined functions can call each other and can be recursive. Function arguments are passed as value or as reference in case of associative arrays. This means, that e.g. a passed string argument points to a copy in memory, but the passed associative array argument point to the same array object. Any change made to the array inside the function changes the same object used outside of the function.  
>
> ![a][102140]  
>
> *output:*  
> ![a][192140]  
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B-II.15) Print `key: value` pair </summary>
> 🌒
>
> This example shows the fact, that associative array elements are not sorted. This is wanted by design. Sorted data structures are inefficient with respect to memory usage and/or speed.  
>
> ![a][102150]  
>
> *output:*  
> ![a][192150]  
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B-II.16) Sort an array's values `asort` </summary>
> 🌒
>
> The example shows how to sort the values of an associative array. The result is written into a new data structure `arr_dest`, in which the keys are replaced with an array index.  
>
> ![a][102160]  
>
> *output:*  
> ![a][192160]  
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B-II.17) Sort array's keys with `asorti` </summary>
> 🌒
>
> This example shows, that also the keys of an associated array can be sorted and stored into a new data structure.  
<
> ![a][102170]  
>
> *output:*  
> ![a][192170]  
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B-II.18) Print awk's internal variables </summary>
> 🌒
>
> The image below shows most of AWK's internal variables. Some of them have invisible symbols assigned. The record separators or -terminator ORS, RS and RT, e.g., have a newline assigned, as can be seen in the output.  
>
> ![a][102180]  
>
> *output:*  
> ![a][192180]  
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B-II.19) Print file with shell command `cat` </summary>
> 🌒
>
> We already saw the function `system()` in B-II.2), which is able to execute shell commands. And `cat` is one way to print the content of a file.  
>
> ![a][102190]  
>
> *output:*  
> ![a][192190]  
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B-II.20) Print file with `getline` </summary>
> 🌒
>
> What we do here, is actually simulate a nested READ FILE block within the BEGIN block. When reading a file as shown in the image below, an moving iterator is pointing to the line to be read next. In order to read the same file again in the same script, it has to be closed first.  
>
> ![a][102200] pictures/CII.20(0).png
>
> *output:*  
> ![a][192200] pictures/II.20(0).png
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B-II.21) Add file to process and print it </summary>
> 🌒
>
> This example shows on line 227,  how a new file name is added to the `ARGV[]` variable. On 228 the file is read line by line, printed to the shell, and then closed.  
>
> ![a][102210]  
>
> *output:*  
> ![a][192210]  
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B-II.22) Read whole file, substitute lines, and print to another file with `>>` </summary>
> 🌒
>
> This example reads a file line by line, checks each line and feeds it into the `gsub()` function. `gsub()` checks for a match between the line and the defined Regex and replaces the matched part with what is stored in the variable `replacement`. In line 240 the resulting line is printed to the shell and in line 241 to a file.  
>
> ![a][102220]  
>
> *output:*  
> ![a][192220]  
>
> 🌒
> </details>
>
>
> <details>
> <summary>📖  B-II.23) Counter variable to see what happens in READ FILE block  </summary>
> 🌒
>
> Here two variables are defined. One holding a character and one holding a number. After that the BEGIN block ends and the READ FILE block 1 starts. It will be interesting to see, what happens to the variables, we defined here.  
>
> ![a][102230]  
>
> *output:*  
> ![a][192230]  
>
> 🌒
> </details>
>
> ### }  
> *end of BEGIN block*  
>  
>  
> *start of READ FILE block 1*  
> ### {  
> <details>
> <summary>📖  B-III.1) Own counter to count loops, loops go over all READ FILE blocks </summary>
> 🌕
>
> This is the first example within the first READ FILE block and it provides us with a few details about AWK's architecture.  
>
>By looking at the first output image, we see that the two counter variables, defined in the BEGIN block are handled differently. The variable `counterx`, to which I assigned a string character, is reused to point to a new integer object initialized with `0`, while the variable `counter`, to which I assigned a string number, is used as defined before in the BEGIN block.  
>
> The images two and three show the two input files, whose names are stored in the ARGV[] variable, and which are going to be read line by line. Both files hold four lines each, which makes eight lines in total. The output shows eight images, one for each iteration and line read. As can be seen in the first image on line 261 the current line is stored in the internal variable `$0`.  
>
> Just to be clear, the loop goes through the whole READ FILE block. The variable `$0` holds the same input file line, from script line 255 of this subsection to script line 371 of subsection B-IV.3).  
>
>In this as well as in each of the following examples, the output images are show together with the infomation, to which iteration step it belongs. This is necessary, becaus in the following three examples, we will se how to terminate the loop for a certain input line or input file, jump directly to start of the loop at script line 255 and go on with the next input line or the next input file.  
>
> ![code][103010]  
>
> *input files:*  
> ![input file 1][50]  
> ![input file 2][51]  
>
> *output:*  
> *iteration 1*  
> ![output at iteration 1][193010]  
>
> *iteration 2*  
> ![output at iteration 2][193011]  
>
> *iteration 3*  
> ![output at iteration 3][193012]  
>
> *iteration 4*  
> ![output at iteration 4][193013]  
>
> *iteration 5*  
> ![output at iteration 5][193014]  
>
> *iteration 6*  
> ![output at iteration 6][193015]  
>
> *iteration 7*  
> ![output at iteration 7][193016]  
>
> *iteration 8*  
> ![output at iteration 8][193017]  
>
> 🌕
> </details>
>
>
> <details>
> <summary>📖  B-III.2) Skip line X in each read input file </summary>
> 🌕
>
> This and the following two subsections show, how to skip input lines or whole input files, as soon as a certain condition is fulfilled. This is equivalent to a `continue` statement in a for- or while loop. It interrupts the execution of the current iteration, jumps to the top of the loop, increases the iterator by one and loads either the next input line or the first line of the next input file into the internal variable `$0`.  
>
> As we can see in the images of the output at iteration 1 and at iteration 5, the condition at code line 267 is fulfilled, which checks, whether the currently loaded line is the first line of the currently loaded file. This is useful, e.g., to skip table headers. The execution of the currently loaded line is immediately terminated. This is done with the `next` statement.  
>
> AWK has two internal variable to count iterations. `FNR` is set to 1, with each new input file that is loaded. `NR` on the other hand is set to 1, when the first input file is loaded and the counter increased which every new line. With `NR` all input files together seem to be only one big input file.  
>
> ![code][103020]  
>
> *output:*  
> *iteration 1*  
> ![output at iteration 1][193020]  
>
> *iteration 2*  
> ![output at iteration 2][193021]  
>
> *iteration 3*  
> ![output at iteration 3][193022]  
>
> *iteration 4*  
> ![output at iteration 4][193023]  
>
> *iteration 5*  
> ![output at iteration 5][193024]  
>
> *iteration 6*  
> ![output at iteration 6][193025]  
>
> *iteration 7*  
> ![output at iteration 7][193026]  
>
> *iteration 8*  
> ![output at iteration 8][193027]  
>
> 🌕
> </details>
>
>
> <details>
> <summary>📖  B-III.3) Skip a line X, all files are seen as only one big file </summary>
> 🌕
>
> In this example, the internal variable `NR` is used in the condition to be checked. As can be see in line 272, if the input line counter `NR` is set to 6, which is the case, when the 6th line is loaded, the condition becomes true. Similar to what was shown in the last example, the `next` statement terminates the iteration step and the programm jumps to code line 255, seen in subsection B-III.1).  
>
> By looking at the output, we also notice, that iteration 1 and 5 indeed never reach the block of code shown in the image below.  
>
> ![code][103030]  
>
> *output:*  
>
> *iteration 2*  
> ![output at iteration 2][193031]  
>
> *iteration 3*  
> ![output at iteration 3][193032]  
>
> *iteration 4*  
> ![output at iteration 4][193033]  
>
> *iteration 6*  
> ![output at iteration 6][193035]  
>
> *iteration 7*  
> ![output at iteration 7][193036]  
>
> *iteration 8*  
> ![output at iteration 8][193037]  
>
> 🌕
> </details>
>
>
> <details>
> <summary>📖  B-III.4) Skip input file X </summary>
> 🌕
>
> In code line 279, the condition to be checked, is whether the currently loaded input line `FILENAME` is line 4 `FNR=4 ` of input file 2 `ARGV[2]`.  
>
> This condition will only be fulfilled at iteration 8. At this point, the current iteration step is terminated and the programm jumps to code line 255, shown in subsection B-III-1). Then the input file counter `ARGIND` is increase by one and the content of ARGV[ARGIND] is written into the internal variable `FILENAME`.  
>
> In case the internal variable `FILENAME` contains a string with a file name, AWK tries to open the file, and on success, to load its first line. This is what happens after iteration 4 normally ended, but at iteration 8 the internal variable `FILENAME` will be empty, because ARGV[] only contains two file names.  
>
> Now, this means, that after iteration 8 is terminated, the loop over all the FILE READ blocks is terminated as well. As we will see later, the programm then jumps to the beginning of the END block.  
>
> ![code][103040]  
>
> *output:*  
>
> *iteration 2*  
> ![output at iteration 2][193041]  
>
> *iteration 3*  
> ![output at iteration 3][193042]  
>
> *iteration 4*  
> ![output at iteration 4][193043]  
>
> *iteration 7*  
> ![output at iteration 7][193046]  
>
> *iteration 8*  
> ![output at iteration 8][193047]  
>
> 🌕
> </details>
>
>
> <details>
> <summary>📖  B-III.5) Print awk's internal variables </summary>
> 🌕
>
> In this example, AWK's internal variables are printed again into the shell. As a result of the three previous blocks, which terminated iterations under certain conditions, only four iterations reach the code shown in the image below. This can be seen by looking at the output images, which are only generated for iterations 2,3,4 and 7. The variable list is the same as in subsection B-II.18).  
>
> ![code][103050]  
>
> *output:*  
>
> *iteration 2*  
> ![output at iteration 2][193051]  
>
> *iteration 3*  
> ![output at iteration 3][193052]  
>
> *iteration 4*  
> ![output at iteration 4][193053]  
>
> *iteration 7*  
> ![output at iteration 7][193056]  
>
> 🌕
> </details>
>
>
> <details>
> <summary>📖  B-III.6) Apply a filter with `if` (put the regex on right hand side)</summary>
> 🌕
>
> AWK is extremly flexible with respect to the filtering out of input lines. In
> fact, even the whole READ FILE block could be preceded with a Regular expression and only those lines, passing the test condition, would be allowed to be processed within the READ FILE block. I think this would be the way to go, for special cases and command line one-liners. But, within a big AWK script, I like the code to behave similar to other high level programming languages.  
>
> Line 310 shows test condition is a Regex within an if-statement. `~` means match and `!~` means no match. With one exception the Regex part is always on the **right hand side**. The exception would be, that you know, what you are doing and the strange behaviour is exactly what you want.  
>
> What the Regex in line 310 actually does, is filtering out iteration 4 (and also iteration 8, if it had not been terminated in subsection B-III.4 before reaching this block of code. As will be explained later in subsection B-IV-3 `prev_line_X` are variables to keep a memory of lines loaded in previous iterations. So this variable used here `prev_line_2`, holds the line two iterations before. Being in iteration 4 and looking back two iterations, we are at iteration 2 with the loaded line `f1 line2 b 2`. This matches the given Regex. The dots in the Regex are operators to match any symbol, character or number. So e.g, lxxx2 would also match.  
>
> ![code][103060]  
>
> *output:*  
> *iteration 2*  
> ![output at iteration 2][193061]  
>
> *iteration 3*  
> ![output at iteration 3][193062]  
>
> *iteration 4*  
> ![output at iteration 4][193063]  
>
> *iteration 7*  
> ![output at iteration 7][193066]  
>
> 🌕
> </details>
>
>
> <details>
> <summary>📖  B-III.7) Sum up field X </summary>
> 🌕
>
> In code line 316, the line content of field 4, which is automatically stored into the internal variable `$4` for each new line loaded, is summed up into variable `sum_col_4`. This happens of course only for those iterations, which actually reach this line of source code.  
>
> ![code][103070]  
>
> *output:*  
> *iteration 2*  
> ![output at iteration 2][193071]  
>
> *iteration 3*  
> ![output at iteration 3][193072]  
>
> *iteration 4*  
> ![output at iteration 4][193073]  
>
> *iteration 7*  
> ![output at iteration 7][193076]  
>
> 🌕
> </details>
>
>
> <details>
> <summary>📖  B-III.8) Get a string and make a substitution on the string with `gsub` </summary>
> 🌕
>
> We have already seen the function `gsub()` in subsection B-II-22) of the BEGIN block. The internal variable `$0` holds the currently loaded line, and the Regex looks for an `l` followed by three arbitrary symbols `.{3}` followed by a `2`, which matches e.g. `line2`. So, we see in the output image of iteration 2 that the variable `target_string` has the substitution text `repl` in it.  
>
> ![code][103080]  
>
> *output:*  
> *iteration 2*  
> ![output at iteration 2][193081]  
>
> *iteration 3*  
> ![output at iteration 3][193082]  
>
> *iteration 4*  
> ![output at iteration 4][193083]  
>
> *iteration 7*  
> ![output at iteration 7][193086]  
>
> 🌕
> </details>
>
>
> <details>
> <summary>📖  B-III.9) Get a string and make a substitution on the string with `gensub` </summary>
> 🌕
>
> The only difference between the built-in functions `gsub()` and `gensub()` is that in the former, the target string to be searched is overwritten, and in the latter, it remains untouched and the result is writtten into a separate variable, which I called `result`.  
>
> ![code][103090]  
>
> *output:*  
> *iteration 2*  
> ![output at iteration 2][193091]  
>
> *iteration 3*  
> ![output at iteration 3][193092]  
>
> *iteration 4*  
> ![output at iteration 4][193093]  
>
> *iteration 7*  
> ![output at iteration 7][193096]  
>
> 🌕
> </details>
>
>
> <details>
> <summary>📖  B-III.10) Make a change to a line and write to another file with `>>` </summary>
> 🌕
>
> In this example the string of the variable `result`, which was calculated at line 324 of the previous example, is printed into the shell as well as appended `>>` into the defined output file.  After running the whole script the output file will hold the lines of iterations 2, 3, 4, and 7, which reach this block of code.  
>
> ![code][103100]  
>
> *output:*  
> *iteration 2*  
> ![output at iteration 2][193101]  
>
> *iteration 3*  
> ![output at iteration 3][193102]  
>
> *iteration 4*  
> ![output at iteration 4][193103]  
>
> *iteration 7*  
> ![output at iteration 7][193106]  
>
> 🌕
> </details>
>
>
> <details>
> <summary>📖  B-III.11) Print file with `cat` </summary>
> 🌕
>
> The example below shows, that also within the READ FILE block, the built-in function `system()` can be used to call shell commands. We already saw the `cat` command in subsection B-II.29), which can be used to print out a file into the shell.  
>
> ![code][103110]  
>
> *output:*  
> *iteration 2*  
> ![output at iteration 2][193111]  
>
> *iteration 3*  
> ![output at iteration 3][193112]  
>
> *iteration 4*  
> ![output at iteration 4][193113]  
>
> *iteration 7*  
> ![output at iteration 7][193116]  
>
> 🌕
> </details>
>  
> ### }  
> *end of READ FILE block 1*  
>  
>  
> *start of READ FILE block 2*  
> ### {  
> <details>
> <summary>📖  B-IV.1) Infos to show, that same loop, same variable values from prev. block </summary>
> 🌕
>
> The code shown below prints the internal variable `NR` and the user defined variable `counter`, which was first used in subsection B-II.23 of the BEGIN block. The resulting outputs show, that the READ FILE block can be divided into several subblocks, each of them sharing the same loop over the lines of the defined input files.  
>
> ![code][104010]  
>
> *output:*  
> *iteration 2*  
> ![output at iteration 2][194011]  
>
> *iteration 3*  
> ![output at iteration 3][194012]  
>
> *iteration 4*  
> ![output at iteration 4][194013]  
>
> *iteration 7*  
> ![output at iteration 7][194016]  
>
> 🌕
> </details>
>
>
> <details>
> <summary>📖  B-IV.2) Build a memory of previous fields by filling associative array </summary>
> 🌕
>
> In code line 363 the internal variables `$2` and `$4` are used to fill an associative array with `key:value` pairs. At each iteration reaching this line of code, it will be checked, whether the key already exists. If it does not exist, as in iterations 2, 3, 4 a new key-value pair is created and printed. In iteration 7 the key `line3` already exists and the value is added to the already existing value, because of the `+=` operator.  
>
> In case, we would like to store previous lines into an associative Array, we would need a unique key like the internal variable `NR` and the value of the internal variable `$0`.  
>
> ![code][104020]  
>
> *output:*  
> *iteration 2*  
> ![output at iteration 2][194021]  
>
> *iteration 3*  
> ![output at iteration 3][194022]  
>
> *iteration 4*  
> ![output at iteration 4][194023]  
>
> *iteration 7*  
> ![output at iteration 7][194026]  
>
> 🌕
> </details>
>
>
> <details>
> <summary>📖  B-IV.3) Build a memory of previous lines by assigning to variables </summary>
> 🌕
>
> This example shows, how to store the three previous lines loaded into the loop. We could of course also use an associative array as described in the last example.  
>
> This ability to build a memory is what makes AWK so much stronger than e.g. `Grep`, which can only process one single line at a time. This ability suddenly opens a whole new field of possible applications. Many problem can be solved theortically as one or more finite state machines and implemented in an AWK script.  
>
> Not shown in this tutorial, but a memory also allows to define and set various types of flags. I e.g. used flags in an AWK function, described [here][403], to parse Bash scripts and print out help- and documentation information into the shell.  
>
> ![code][104030]  
>
> *output:*  
> *iteration 2*  
> ![output at iteration 2][194031]  
>
> *iteration 3*  
> ![output at iteration 3][194032]  
>
> *iteration 4*  
> ![output at iteration 4][194033]  
>
> *iteration 5*  
> ![output at iteration 7][194036]  
>
> 🌕
> </details>
>  
> ### }  
> *end of READ FILE block 2*  
>
> *start of END block*  
> ### END {  
> <details>
> <summary>📖  B-V.1) Print associative array from FILE block 2  </summary>
> 🌘
>
> This is the first example of the END block, which is executed as soon as the loop in the READ FILE block is either completed or terminated. Here, we just print the associative array from subsection B-IV.2). As expected this work perfectly fine.
>
> ![code][105010]  
>
> *output:*  
> *after iteration 8*  
> ![output after iteration 8][195017]  
>
> 🌘
> </details>
>
>
> <details>
> <summary>📖  B-V.2) Print some footer message </summary>
> 🌘
>
> The last example just prints some footer message into the shell. The END block can e.g. be used to add summary information to a report, which was generated by parsing log files, tables or HTML- and XML files. For HTML files of course already exist highly efficent tools, which can e.g. be used within a Python script.
>
>
> That's it, congratulation! We already reached the end of one of the most informative and comprehensive free tutorials about Gnu AWK scripting, that can be found on the internet. After a short break, you probably also want to have a look at the [link section][5] below or even visit one of my other repositories. You can find all the links on the [Home page][302] of this Wiki repository. If you would like to make a donation you can go to the [About Me][6] section or click the Paypal Donate-button. 
>
> Thank you very much for reading this tutorial. I hope you enjoyed it!
>
> ![code][105020]  
>
> *output:*  
> *after iteration 8*  
> ![output after iteration 8][195027]  
>
> 🌘
> </details>
>  
> ### }  
> *end of END block*  
>
>
> 📚
> </details>
>
> #### C) The whole AWK Script in text form
>
> <details>
> <summary>📖  C) show me the whole script in text form </summary>
> 📚
>
> ```awk
> #!/usr/bin/awk -f
> 
> # AWK Tutorial Script
> # =============================================================================
> # Called with: ./scriptname.awk arg1='hi from Shell' arg2 inputfile.txt
> # Interpreter/shebang: #!/usr/bin/awk -f
> # -----------------------------------------------------------------------------
> # Author: Roland Benz
> # Date: 13. Dec. 2018
> # -----------------------------------------------------------------------------
> # Content:
> # I) begin of USER DEFINED FUNCTION block
> #   I.1) User defined function `myfunc()`
> # II) begin of BEGIN block
> #   II.1) Print some header message 
> #   II.2) Call an external command without control over output
> #   II.3) Call an external command with control over output
> #   II.4) Print the command line arguments `-v arg=`
> #   II.5) Print the command line arguments `arg`
> #   II.6) Make a calculation
> #   II.7) Make another caluculation
> #   II.8) Make a substring with `substr`
> #   II.9) Split a string into an associative array (=Python dictionary / Java hash map)
> #   II.10) Check if Regex does match a string or vice versa
> #   II.11) Make an associative array
> #   II.12) Print if key is in associative array
> #   II.13) Make a multi dimensional array (indexed with default separator \034 as 1\0341)
> #   II.14) Call user defined function `myfunc()` 
> #   II.15) Print `key: value` pair
> #   II.16) Sort an array's values `asort`
> #   II.17) Sort array's keys with `asorti`
> #   II.18) Print awk's internal variables
> #   II.19) Print file with shell command `cat`
> #   II.20) Print file with `getline`
> #   II.21) Add file to process and print it
> #   II.22) Read whole file, substitute lines, and print to another file with `>>` 
> #   II.23) Counter variable to see what happens in READ FILE block 
> # III) begin of READ FILE block 1
> #   III.1) Own counter to count loops, loops go over all READ FILE blocks
> #   III.2) Skip line X in each read input file
> #   III.3) Skip a line X, all files are seen as only one big file
> #   III.4) Skip input file X
> #   III.5) Print awk's internal variables
> #   III.6) Apply a filter with `if` (put the regex on right hand side)
> #   III.7) Sum up field X
> #   III.8) Get a string and make a substitution on the string with `gsub`
> #   III.9) Get a string and make a substitution on the string with `gensub`
> #   III.10) Make a change to a line and write to another file with `>>`
> #   III.11) Print file with `cat`
> # IV) begin of READ FILE block 2
> #   IV.1) Infos to show, that same loop, same variable values from prev. block
> #   IV.2) Build a memory of previous fields by filling associative array
> #   IV.3) Build a memory of previous lines by assigning to variables
> # V) begin of END block
> #   V.1) Print associative array from FILE block 2 
> #   V.2) Print some footer message
> # -----------------------------------------------------------------------------
> 
> 
> # I) begin of USER DEFINEND FUNCTION block
> # I.1) User defined function
> function myfunc(g_1, g_2,    l_1, l_2){  #global-args <spaces> local-args
>   print "-----I.1-------\n"
>   printf("g_1=%s, g_2=%s, l_1=%s, l_2=%s", g_1, g_2, l_1,l_2)
>   return 1234
> }
> # I) end of USER DEFINEND FUNCTION block
> 
> 
> 
> # II) begin of BEGIN block
> BEGIN{
>   
>   # II.1) Print some header message 
>   print "=====II.1==========================================================\n"
>   print "start the awk script\n"
>   print "===================================================================\n"
>   
>   # II.2) Call an external command without control over output
>   print "\n-----II.2-------"                
>   system("date");                       # `system("shell command")`
>   
>   # II.3) Call an external command with control over output
>   print "\n-----II.3-------"
>   cmd="date"                            # variable assignment
>   cmd | getline out                     # `cmd |` calls cmd as a shell command
>   printf("date=%s\n", out)              # `getline out` assigns to variable out
> 
>   # II.4) Print the command line arguments `-v arg=`
>   print "\n-----II.4-------"
>   printf("arg1=%s\n", arg1)         
> 
>   # II.5) Print the command line arguments `arg`
>   print "\n-----II.5-------"
>   printf("ARGC=%d\n", ARGC)
>   for (i = 0; i < ARGC; i++){
>     printf "\tARGV[%d] = %s\n", i, ARGV[i]
>   }
>   
>   # II.6) Make a calculation
>   print "\n-----II.6-------"
>   res = ((2*2+8)/4)^(4-1)                   # `^` to the power of
>   mod = res%7                               # `%` modulo
>   printf("res=%f, mod=%f\n", res, mod)
>   
>   # II.7) Make another caluculation
>   print "\n-----II.7-------"
>   pi=3.14159265359                           # variable assignment
>   res = sin(pi/4)                            # sinus
>   printf("res=%f\n", res)
> 
>   # II.8) Make a substring with `substr`
>   print "\n-----II.8-------"
>   string="this is a string to cut..."
>   substring=substr(string,18,6)              #substr(string, from, length)
>   printf("substring=%s\n",substring)
> 
>   # II.9) Split a string into an associative array
>   print "\n-----II.9-------"
>   string="this;   is;;  a;string;;  to;;;; split"
>   regex=";+[ ]*"                             # regex as delimiter
>   split(string, dict, regex, seps)           # splits string into assoc. array
>   for (key in dict){                         # iterate through assoc. array keys
>     printf("key=%s\nvalue=%s\n", key, dict[key]) #same as Python dict / Java hash map
>   }
> 
>   # II.10) Check if Regex does match a string or vice versa
>   print "\n-----II.10-------"
>   string="This is a test string: trying to match a regex"
>   regex="test.*:"
>   printf("string=%s\nregex=%s\n", string, regex)
>   match(string, regex)                  # tests regex on string 
>   print "string matched at position: "  # overwrite awk's internal vars
>   printf("RSTART=%s\n", RSTART)         # RSTART: match from (no match 0)
>   printf("RLENTH=%s\n", RLENGTH)        # RLENGTH: match length (no match -1)
>   
>   # II.11) Make an associative array
>   print "\n-----II.11-------"
>   dict["name"]="King Kong"
>   dict["size"]=19.76
>   printf("name=%s, size=%d\n", dict["name"], dict["size"])
> 
>   # II.12) Print if key is in associative array
>   print "\n-----II.12-------"
>   key="size"
>   if (key in dict){                          # checks if key exists
>     printf("size=%d\n", dict[key])
>   }
>   
>   # II.13) Make a multi-dimensional array
>   print "\n-----II.13-------"
>   mat[1][1]=99                       #indexed with separator \034 as 1\0341
>   printf("mat_1_1=%d\n", mat[1][1]) 
> 
>   # II.14) Call user defined function `myfunc()`
>   print "\n-----II.14-------"
>   out=myfunc("hi","there","my","func")      
>   printf("\nout=%d\n",out)
> 
>   # II.15) Print `key: value` pair
>   print "\n-----II.15-------"
>   arr_source[4]="ra"             
>   arr_source[1]="bu"
>   arr_source[2]="ko"
>   arr_source["hi"]="ni"
>   arr_source["ho"]="43"
>   arr_source["ha"]="..."
>   for (key in arr_source){
>     printf("arr_source:: %s : %s\n", key, arr_source[key])
>   }
> 
>   # II.16) Sort an array's values with `asort`
>   print "\n-----II.16-------"
>   asort(arr_source, arr_dest)        # reads arr_source and sorts into arr_dest
>   for (key in arr_dest){
>     printf("arr_dest:: %s : %s\n", key, arr_dest[key])
>   }
> 
>   # II.17) Sort array's key with `asorti`
>   print "\n-----II.17-------"
>   asorti(arr_source,arr_dest)        # reads arr_source and sorts into arr_dest
>   for (key in arr_dest){
>     printf("array_index_i=%s\n", arr_dest[key])
>   }
>   
>   # II.18) Print awk's internal variables
>   print "\n-----II.18-------"
>   printf("FILENAME=%s\n", FILENAME)         # current file read
>   printf("ARGV[ARGC-1]=%s\n", ARGV[ARGC-1]) # contains all files to be read
>   printf("ARGC=%s\n", ARGC)                 # size of ARGV
>   printf("ARGIND=%s\n", ARGIND)             # iterator of ARGV
>   printf("FNR=%s\n", FNR)                   # line number of file
>   printf("FS=%s\n", FS)                     # field separator
>   printf("NF=%s\n", NF)                     # number of fields in current line
>   printf("NR=%s\n", NR)                     # line number over all files
>   printf("OFS=%s\n", OFS)                   # output field separator
>   printf("ORS=%s\n", ORS)                   # output record separator
>   printf("RS=%s\n", RS)                     # input record separator
>   printf("RT=%s\n", RT)                     # record terminator
>   printf("RSTART=%s\n", RSTART)             # written by match()
>   printf("RLENTH=%s\n", RLENGTH)            # written by match()
>   printf("SUBSEP=%s\n", SUBSEP)             # array index separator `\034`
>   printf("SYMTAB[\"out\"]=%s\n", SYMTAB["out"]) # all global variables
>   printf("FUNCTAB[1]=%s\n", FUNCTAB[1])         # all user defined functions
>   printf("PROCINFO[\"pid\"]=%s\n", PROCINFO["pid"])   # process id
>   printf("PROCINFO[\"ppid\"]=%s\n", PROCINFO["ppid"]) # process parent id
>   printf("PROCINFO[\"strftime\"]=%s\n", PROCINFO["strftime"]) # time format
>   printf("PROCINFO[\"FS\"]=%s\n", PROCINFO["FS"])             # field separator
> 
>   # II.19) Print file with shell command `cat`
>   print "\n-----II.19-------"
>   file = "./file_in_1.txt"
>   print "file: " file
>   system("cat " file)
> 
>   # II.20) Print file with `getline`
>   print "\n-----II.20-------"
>   while ((getline<file) > 0) {      # boilerplate code to read lines from file
>     print;                          # per default `print` prints line
>   } 
>   close(file)                       # always close file to be able to read again
>   
>   # II.21) Add file to `ARGV` to process and print it
>   print "\n-----II.21-------"
>   file_new = "file_in_2.txt"        # assign new file to read
>   print "file: " file_new
>   {ARGV[ARGC] = file_new ; ARGC++}  # add new file to awk's internal variable 
>   while ((getline<file_new) > 0) {print}
>   close(file)                       #always close to be able to read again
>   
>   # II.22) Read whole file, substitute lines, and print to another file with `>>`
>   print "\n-----II.22-------"
>   file_in = "./file_in_1.txt"                # assign file to read from
>   file_out = "./file_out_1.txt"              # assign file to write to
>   while ((getline line < file_in) > 0) {     # read line from file
>    regex="l.{3}4"                            # regex to be applied
>    replacement="repl"                        # matched part to be replace with
>    target_string=line                        # string to be substituted
>    gsub(regex, replacement, target_string)   # substitution of matched part
>    printf "print: " target_string "\nto file: " file_out "\n"
>    printf ("%s\n",target_string) >> file_out # boilerplate code to append
>   }
>   
>   # II.23) Counter variable to see what happens in READ FILE block 
>   print "\n-----II.23-------"
>   counterx = "x"               # string variable
>   counter = "100"              # integer variable
>   print counterx "\n" counter
> }
> # II) end of BEGIN block
> 
> 
> # III) begin of READ FILE block 1
> {
>   # III.1) Own counter to count loops, loops go over all READ FILE blocks
>   print "\n---III.1-------------------------------------------------------"
>   counterx=counterx+1           # new variable starts with 1
>   counter=counter+1             # old variable goes on with 101
>   printf("counterx=%d\n", counterx)
>   printf("counter=%d\n", counter)
>   printf("line=%s\n", $0)
>   print "-----III.1-------------------------------------------------------\n"
> 
>   # III.2) Skip line X in each read input file
>   print "\n-----III.2-------"
>   print "skip line if FNR is 1; FNR= " FNR
>   if (FNR == 1){print ">>>>>>>>>>skipped FNR==1" ;next}
> 
>   # III.3) Skip a line X, all files are seen as only one big file
>   print "\n-----III.3-------"
>   print "skip line if NR is 6; NR= " NR
>   if (NR == 6){print ">>>>>>>>>>>skipped NR==6" ;next}
>   
>   # III.4) Skip input file X
>   print "\n-----III.4-------"
>   print "skip file if FNR is 4 in ARGV[2]; FNR= " FNR
>   print "ARGV[ARGIND]= " ARGV[ARGIND]
>   print "ARGV[2]= " ARGV[2]
>   if ( (FNR == 4) && (ARGV[2] == FILENAME) ) {
>     print ">>>>>>>>>>>>>skipped FILE 2 after FNR==3" ;nextfile
>   }
>   
>   # III.5) Print awk's internal variables
>   print "\n-----III.5-------"
>   printf("FILENAME=%s\n", FILENAME)         # current file read
>   printf("ARGV[ARGC-1]=%s\n", ARGV[ARGC-1]) # contains all files to be read
>   printf("ARGC=%s\n", ARGC)                 # size of ARGV
>   printf("ARGIND=%s\n", ARGIND)             # iterator of ARGV
>   printf("FNR=%s\n", FNR)                   # line number of file
>   printf("FS=%s\n", FS)                     # field separator
>   printf("NF=%s\n", NF)                     # number of fields in current line
>   printf("NR=%s\n", NR)                     # line number over all files
>   printf("OFS=%s\n", OFS)                   # output field separator
>   printf("ORS=%s\n", ORS)                   # output record separator
>   printf("RS=%s\n", RS)                     # input record separator
>   printf("RT=%s\n", RT)                     # record terminator
>   printf("RSTART=%s\n", RSTART)             # written by match()
>   printf("RLENTH=%s\n", RLENGTH)            # written by match()
>   printf("SUBSEP=%s\n", SUBSEP)             # array index separator `\034`
>   printf("SYMTAB[\"out\"]=%s\n", SYMTAB["out"]) # all global variables
>   printf("FUNCTAB[1]=%s\n", FUNCTAB[1])         # all user defined functions
>   printf("PROCINFO[\"pid\"]=%s\n", PROCINFO["pid"])   # process id
>   printf("PROCINFO[\"ppid\"]=%s\n", PROCINFO["ppid"]) # process parent id
>   printf("PROCINFO[\"strftime\"]=%s\n", PROCINFO["strftime"]) # time format
>   printf("PROCINFO[\"FS\"]=%s\n", PROCINFO["FS"])             # field separator
>   
>   # III.6) Apply a filter with `if` (put the regex on right hand side)
>   print "\n-----III.6-------"
>   printf ("prev_line_2=%s\n", prev_line_2)
>   if(prev_line_2 !~ /l...2/ ) {              # `!~` if no match, `~` if match 
>     printf("$0=%s\nP1=%s\nP2=%s\nP3=%s\n", $0, prev_line_1, prev_line_2, prev_line_3)
>   } 
>   
>   # III.7) Sum up field X
>   print "\n-----III.7-------"
>   sum_col_4 += $4
>   printf("sum_col_4=%d\n", sum_col_4)
> 
>   # III.8) Get a string and make a substitution on the string with `gsub`
>   print "\n-----III.8-------"
>   regex="l.{3}2"
>   replacement="repl"
>   target_string=$0
>   gsub(regex, replacement, target_string)                 # target_string written
>   print "$0: " $0
>   printf("target_string=%s\n", target_string)
> 
>   # III.9) Get a string and make a substitution on the string with `gensub`
>   print "\n-----III.9-------"
>   regex="l.{3}2"                   # `.{3}` three arbitrary symbols
>   replacement="repl"
>   option="g"                       # replace global, i.e. all matches in string
>   target_string=$0
>   result = gensub(regex, replacement, option, target_string) # target_string read
>   print "$0: " $0
>   printf("target_string=%s\nresult=%s\n", target_string, result)
> 
>   # III.10) Make a change to a line and write to another file with `>>`
>   print "\n-----III.10-------"
>   file_out= "./out_1_"FILENAME                     # assign file to write to
>   printf ("write %s to %s \n", result, file_out)
>   printf ("%s\n",result) >> file_out               # append line to file
> 
>   # III.11) Print file with `cat`
>   print "\n-----III.11-------"
>   file = "./file_in_1.txt"                         # assign file to read from 
>   print "file: " file
>   system("cat " file)                              # `cat` shell command
>   
> }
> # end of READ FILE block 1
> 
> 
> # IV) begin of READ FILE block 2
> { 
>   #IV.1) Infos to show, that same loop, same variable values from prev. block
>   print "\n-----IV.1-------"
>   printf("NR=%s\n", NR)                 
>   printf("counter=%d\n", counter)       
>   
>   # IV.2) Build a memory of previous fields by filling associative array
>   print "\n-----IV.2-------"
>   { lines[$2]+=$4  }     # field 2 as key, field 4 as value
>   { for (line in lines) print line, lines[line] }
>   
>   # IV.3) Build a memory of previous lines by assigning to variables
>   print "\n-----IV.3-------"
>   prev_line_3 = prev_line_2
>   prev_line_2 = prev_line_1
>   prev_line_1 = $0 
>   printf("$0=%s\nP1=%s\nP2=%s\nP3=%s\n", $0, prev_line_1, prev_line_2, prev_line_3)
> 
> }
> # IV) end of READ FILE block 2
> 
> 
> # V) begin of END block
> END{
>  
>   # V.1) Print associative array from FILE block 2 
>   print "\n-----V.1-------"
>   { for (line in lines) print line, lines[line] }
>   
>   # V.2) Print some footer message
>   print "\n-----V.2-------"
>   print "end script" 
> 
> }
> # V)end of END block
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
qoolixiloop, 13. Dec. 2018  




[//]: # (links only needed for 'qool-tmux-loop.wiki')

[1]: #-the-gnu-awk-tutorial
[2]: #a-the-content-of-this-tutorial
[3]: #b-the-awk-script
[4]: #c-the-whole-awk-script-in-text-form
[5]: #-links
[6]: #-about-me

[50]: pictures/aaa_in_1.png
[51]: pictures/aaa_in_2.png
[52]: pictures/aaa_out_1.png
[53]: pictures/aaa_out_1_of_in_1.png
[54]: pictures/aaa_out_1_of_in_2.png

[100001]: pictures/C1.png
[100002]: pictures/C2.png
[100003]: pictures/C3.png
[100004]: pictures/C4.png
[100005]: pictures/C5.png
[100006]: pictures/C6.png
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



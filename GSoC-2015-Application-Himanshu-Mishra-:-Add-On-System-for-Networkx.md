# About Me   

## Basic Information

**Name:** Himanshu Mishra

**University**: [Indian Institute of Technology, Kharagpur](http://en.wikipedia.org/wiki/Indian_Institute_of_Technology_Kharagpur)

**Email:**: himanshu2014iit@gmail.com

**IRC:** orkohunter

**Github:** [OrkoHunter](https://www.github.com/orkohunter)

**Blog:** http://blog.himanshumishra.in

## Personal Background

I am a first year student of IIT Kharagpur, India. I'm pursuing a degree in Mathematics and Computing. I work on Linux Mint 17 LTS. I love Sublime Text for its slick user interface, extraordinary features and amazing performance. I'm proficient in C and Python. I like Python because it easily lets me convert my ideas into code.

#The Project   
##The Problem and Motivation   

NetworkX being a pure python library provides a swift way for people to use it because python doesn't need a compiler, so everything goes smoothly on the python interpreter. In spite of that, it is realized that there also exists other graph packages written in other programming languages. While they being written in compiled languages, they offer rich functionalities whose reimplementation in Python is an important task. While some of the common fuctionalities between networkx and other packages have greater performance in them due to their use of compiled languages. This motivates us strongly to integrate them with NetworkX and make it more awesome.

Related to the add-ons, in [#1325](https://www.github.com/networkx/networkx/issues/1325) it was suggested to remove the drawing package out of the NetworkX core package. The thought is that graph drawing would be more interesting in developing purposes for those developers who are interested in visual elements, external graphics packages rather than algorithms and data structures. Keeping it under NetworkX umbrella as `NetworkX-Matplotlib` would make it more easier to develop and maintain.

##The Plan   

Integration doesn't seem to have a single and best way. There are mixed ideas discussed in [#1167](https://github.com/networkx/networkx/issues/1167) to choose the way of implementation.
As I sum up, there are mainly two ways to do this.

1. Handling every add-on package in `networkx.external`. All of their necessary modules would reside in the respective sub-directory of the package in `networkx.external`. Then writing codes to NetworkX that interfaces between NetworkX objects and bare lists/arrays expected by the add-on package. Decorators and namespaces can be handled in `networkx.utils`. And lastly, changing `setup.py` to handle installation related issues, the way Cython works. When Cython is not available, it would skip the installation part of the add-on and everything would work as if there is no add-on system for NetworkX.
But this will lead to complication as all those codes in NetworkX for the add-on packages and their modules itself would still remain there, unused and counterproductive. That's why we should go on for the other way.

2. Having add-ons as "optional components" under NetworkX umbrella. First of all NetworkX proper should not take those add-ons for granted that they would reliably exist. If so, then they should become an integral part of NetworkX alike NumPy and SciPy. Further, adding more add-ons should be as smooth as appending a list of add-ons. So, the idea is that `setup.py` should inspect and load configurations from `networkx.addons` and let the add-ons decide whether they can be installed or not.


##Execution (Prototype)
--To Do--

##Timeline(Tentative)   
--To Do--

##References   
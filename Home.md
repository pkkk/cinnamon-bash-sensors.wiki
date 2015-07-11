Welcome to the cinnamon-bash-sensors wiki!

Simple and utterly flexible Cinnamon applet that displays the output of Bash commands you wrote.

Benefits:
* Bash-based: you write scripts by your own, so applet will display anything you want (not only temperatures: uptime, top process, everything possible) and in any format
* universal: all hardware supported (see above)
* fast: applet is extremely light, the only performance bottleneck is your commands (measure your script by `time` command, be aware runtime should not exceed 0.05 seconds, otherwise your Cinnamon will start to freeze)
* robust: if anything isn't working you know where to find the root cause (your command) and don't wait while maintainer updates its applet

But requires:
* some bash scripting skills: pipes and standard commands to format your ouput
* knowledge of your system (you should test your sctipts in console first, do you know what to run to get CPU temperature?)

Notes:
* newlines removed from output

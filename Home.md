## Overview

The getopt gem is a simple command line parsing library. It provides two classes - Getopt::Long and Getopt::Std.

## Installation

`gem install getopt`

## Using Getopt::Std

```
require 'getopt/std'
	
# Look for -o with argument, and -I and -D boolean arguments
opt = Getopt::Std.getopts("o:ID")

if opt["I"]
  # Do something if -I passed
end
		
if opt["D"]
  # Do something if -D passed
end
		
if opt["o"]
  case opt["o"]
    # blah, blah, blah
  end
end
```
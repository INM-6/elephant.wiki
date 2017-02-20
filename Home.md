#Welcome to the inm6 elephant wiki!#
Here are some coding guidelines for elephant

##  Guidelines##
https://github.com/numpy/numpy/blob/master/doc/
https://github.com/INM-6/jelephant/blob/master/jelephant/templates/code_style_guideline.py


***Example*** (not sure if applicable within read the docs):
http://scikit-learn.org/stable/documentation.html 

## Function Parameters ##
* Functions should allow only 1 AnalogSignal as input and not a list of AnalogSignals, unless
    * The function works on AnalogSignals of different lenths AND
    * The function can't b replaced by [f(_) for _ in list] or sum([f(_) for _ in list])
* Write 'spiketrains' or 'spiketrain' instead of 'sts' or 'st'
* Use 'binsize' instead of 'bin_size'
* Write full names 
* Do not use ‘x’, ‘v’ if the context is not clear, better would be signal or vector
* Use 'matrix' instead of 'mat' 
* Use 'width' instead 'w' 
* T_start or just start ? 
* Quantity scalar? 
* Possible to leave out the names for parameter, e.g., Return int? (numpy doc says it is ok. AY: I do prefer always with names)
* Use x_x notation for names not CamelCase or similar
* If you want to use xrange as defined in Python 2, use xrange function from the six package in Python 3

## Documentation ##
### Correct Naming ####
* neo.AnalogSinal or neo.core.AnalogSingal,  numpy.ndarray, quantities.Quantity
* List of neo.AnalogSignal or List of neo.AnalogSignal objects 
* Do not reference hidden functions
* ‘Default’ as last in the documentation and in a new line
* Default is or Default: … 
* Examples should be runnable (complete) -> doctest
* References should go into the field References



* Examples should go into Examples field not in main documentation 
* Functions should have meaningful names
    * Maybe indicating the main method? At least in the examples
* Does not need to cite the same references in the module twice or more
* Documentation should have a short introductory sentence 
* Module should have introduction at the top
* Authors contribution, should be on module top, example see current_source_density
    * Should describe who did what in a sentence 
* Import order, from general (e.g. Python intern modules) to external dependencies to elephant, put from … import … on top 
* Use full names when import … as (exclude standardized names e.g. pq, np) 
* n_xxx is alright if n is the number of xxx 

## TODOs ##
* Need a standardized reference style
* Check and update references (e.g. asset: not in press anymore)
* Based on code … should go to Notes or as a last short sentence in the main top documentation of the function 
* How to explain kwargs, still no good solution, see matplotlib
  


The purpose of the “no_regression_test” is to compare the results of simulation with the references results given on input. 

It allows to user to check if both are the same, it means that the model behaviour has not change after the modifications.   

In the situation where changes in WALTer ‘improve’ the model (bug fixes, improvement) and change the output, the global test will fail. In such cases, the user can change the reference using the “change_ref” function located in the module (src/walter/change_ref.py)

In the case user want to change the scenario of the reference simulation, he will have to change the sim_scheme_ref.csv file, located in (src/walter_data/). 

For the 2 last situations don’t forgot to commit the file changed. 
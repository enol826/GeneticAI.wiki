* ## What is it?
This source code allows you to model a problem using a genetic algorithm schema. You can use the type of chromosome you like and implement your own fitness function.

* ## How to use it?
1. Create your own class (e.g. Application) and make it extend from the Algorithm abstract class.

2.	Implement the _double fitness(Object [] chromosome)_ method, which should return a double number representing how good a specific Individual is in terms of its chromosome.
**NOTE:** The fitness function is supposed to be a positive number (i.e. >= 0)

3.	In your _main_ method, create an Application object. 

4.	The Config class sets all the parameters of your algorithm (the alphabet of the chromosome, probability of crossover, number of generations…).

5.	Use the _setConfig_ method in order to provide the Algorithm class with your configuration parameters.
**NOTE:** A Config object is always expected. Otherwise, a exception will be raised.

6.	Use the _init()_ method to start the Algorithm.

class Application extends Algorithm {

	    public double fitness(Object [] chromosome) {
		
	    }

	    public static void main(String [] args) {
		    Config config = new Config( …. );
		    Application application = new Application();
		    application.setConfig(config);
		    application.init();
	    }
	
}

* ## How to create a Config object?
As said, the Config class provides the Algorithm with all the parameters needed. Just create an object providing the constructor the expected parameters:

**public Config(Object[] alphabet, double pCrossOver, double pMutation, int numGenerations, int numIndividuals, int chromoLength, int elitismNumber, [String file])**

1. ### Object [] alphabet
The encoding of the algorithm. It can be any object, though typical encoding types are Integer or String.

2. ### double pCrossOver
The probability of perfoming the crossover operation

3. ### double pMutation
The probability of perming the mutation operation

4. ### int numGenerations
The numbers of generations of the algorithm

5. ### int numIndividuals
The number of individuals for each generation. It must be a multiple of 2.

6. ### int chromoLength
The length of the chromosome.

7. ### int elitismNumber
The number of Individuals to pass to next generation under the elitism means

8. ### String file
The path of the file where solutions will be stored. This is an optional parameter.

	Config config = new Config(…)

* ## How to see the results?
Use the show() method. In the previous example:
	application.show()

* ## How to keep the results?
Use the _toFile()_ method. This will store the results of each Individual and Generation a the file provided in the Config object.

The _examples_ directory for 'real-world' modeling problems.


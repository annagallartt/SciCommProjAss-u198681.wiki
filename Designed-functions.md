In first place, a **class called "individual"** was created. It was used to create the population and initialize the algorithm. The attributes of the class were: number of genes, genotype and fitness. The value of the genes could be a continuous value between 0 and 1. 

**Class individual**:
   
    def __init__ (self, n=1, bslow = [0,0], bhigh = [1,1], g= [], fitness = 0):
       
        #definition of the attributes
        self.ngenes = n
        self.fitness = fitness
       
        #range of the genotype: 
        self.boundslow = bslow
        self.boundhigh = bhigh
        
        if len(g) == 0:   #if the genotype is not defined, a genotype is created. 
            self.genotype = np.random.uniform(low=self.boundslow, high=self.boundhigh, size=self.ngenes)
           
        else:
            self.genotype = np.array(g) #en el cas que el genotype estigués definit
           
   
    def set_random_genotype (self):
        self.genotype = np.random.uniform(low=self.boundslow, high=self.boundhigh, size = self.ngenes)



**Assign fitness function**

Here we can see a part of the code of the assign_fitness function. The value of the fitness is calculated with the mean squared error. 
    
  def assign_fitness (x,y,individu): 
   
      y = a*x + b
      MSE = np.mean(np.square(y - ysoroll)) #calcul del mean-square 
       
      fitness = 1.0/MSE 
      return fitness



**Mutation function**


  def mutate(individu, p_mut, sigma):

      for i in range(individu.ngenes): #we mutate all the genes 
          if np.random.rand() < p_mut: #it is decided if the mutation is done or not

A random new value is generated, following a normal distribution. Sigma needs to be defined. The higher the sigma, the more probability of mutation:
             mutacio = np.random.normal(loc=0, scale=sigma) 
    

**Selection function** 


  def select(x, y, poblacio):
      pares = []
      fitness_array = []

      #Calculation of the fitness for all the population: 
      for individu in poblacio:
          fitness = assign_fitness(x, y, individu) #calculation of the fitness with the function 
          individu.fitness = fitness #afegim latribut fitness en el individu
          fitness_array.append(fitness) #afegim totes les fitness en una llista buida

      if not fitness_array:
          return pares  

      #Selection of the first father 
      index1, pare1_fitness = fitness_index(fitness_array)
      pare1 = poblacio[index1]
      pares.append(pare1)

      #We eliminate the first father from the population
      poblacio.pop(index1)
      fitness_array.pop(index1)

Following, we would have to do the same procedure for selecting the second father. The selection is done with a function called fitness_index, in which given an array of values of fitness one fitness is selected following the "fitness-proportionate selection". The code for the selection function called fitness_index is here: 


  def fitness_index(vector):
      n = len(vector)
      if n == 0:
          return None, None  #if the vector is empty, return None 
    
      vector_ordenat = np.sort(vector) #we use the sort function from numpy to sort the vector
    
      #cumulative sum
      suma_acumulativa = np.cumsum(vector_ordenat) #function cumsum de numpy does the cumulative sum
    
      #a random value of r is chosen from the different indexes of the vector suma_cumulativa 
      r = np.random.uniform(0, suma_acumulativa[n-1]) 
    
      index = np.searchsorted(suma_acumulativa, r)
    
      return index, vector[index] 


Then we have the crossover function, in which from the 2 parents, it returns 2 new individuals. The genotypes of the new individuals are determined following the method of _simulated binary crossover_. 


  def mate (p1,p2,fact):
   
      #we do a copy of the parents to create the new generation 
      f1 = p1.copy()
      f2 = p2.copy()
   
      #we choose a random value between 0 and 1 
      u = random.uniform(0,1)
   
      #depending on the value of u we calculate beta 
      if u <= 0.5:
          beta = (2*u)**(1/(fact+1))
       
      else:
          beta = (1/(2*(1-u)))** (1/(fact+1))
       
      #aplication of the crossover
   
      for i in range (len(p1)):
          f1[i] = (1/2)*(((1+beta)*p1[i])+((1-beta)*p2[i]))
          f2[i] = (1/2)*(((1-beta)*p1[i])+((1+beta)*p2[i]))
   
      return f1, f2



   

  
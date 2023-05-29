In first place, a **class called "individual"** was created. It was used to create the population and initialize the algorithm. The attributes of the class were: number of genes, genotype and fitness. The value of the genes could be a continuous value between 0 and 1. 

class individual:
   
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
    



  
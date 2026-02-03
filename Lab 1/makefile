averager: main.o myfunctions.o main.o 
	g++ -o averager main.o myfunctions.o main.o 
main.o: main.cpp myfunctions.h  
	g++ -c main.cpp 
myfunctions.o: myfunctions.h myfunctions.cpp 
	g++ -c myfunctions.cpp 
main.o: myfunctions.h main.cpp 
	g++ -c main.cpp 
clean:
	rm *.o averager 
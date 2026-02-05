averager: main.o main.o myfunctions.o 
	g++ -o averager main.o main.o myfunctions.o
main.o: main.cpp  myfunctions.h 
	g++ -c main.cpp 
main.o: myfunctions.h main.cpp 
	g++ -c main.cpp 
myfunctions.o: myfunctions.h myfunctions.cpp 
	g++ -c myfunctions.cpp 
clean:
	rm *.o averager 
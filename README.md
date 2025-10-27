# happy diwali 
# menu program 2
    import time
	import os
	os.system('cls')
	def prime (a):
	    fac = 0
	    for i in range(1, a +1):
	        if (a%i == 0):
	            fac+=1
	    if (fac == 2):
	        print ("number is prime ")
	    else :
	        print ("number is not prime")
	    return "thank you"
	   
	def perfect(n):
	   
	    s=0
	    for i in range (1,n):
	        if (n%i==0):
	            s=s+i
	    if (s==n):
	        print("number is perfect")
	    else :
	        print ("number is not perfect")
	    return "thank you "
	 
	def armstrong (a):
	    x = a
	    b = 0
	    d = 0
	    while (a != 0 ):
	        d = a%10
	        b = b + d **3
	        a = a//10
	    if (x == b):
	        print("number is armstrong ")
	    else :
	        print ("number is not armstrong")
	    return "thank you"
	 
	def palindrome (a):
	    x = a
	    b = 0
	    d = 0
	    while (a != 0 ):
	        d = a%10
	        b = b*10 + d
	        a = a//10
	    if (x == b):
	        print("number is palindrome ")
	    else :
	        print ("number is not palindrome")
	    return "thank you"
	 
	def fibonacci(n):
	    if (n>=2):
	       
	        h = 0
	        l= 1
	        print(h)
	        print(l)
	        for i in range (n):
	            sum = l+h
	            h=l
	            l=sum
	            print(sum)
	    elif (n==1):
	        print(0)
	    return "thank you "
	 
	 
	 
	def leap_year (a):
	    if (a % 4 == 0):
	        print(a,"is a leap year ")
	    else :
	        print(a,"is not a leap year")
	    return "thank you"
	 
	def odd_even (a):
	    if (a%2==0):
	        print (a,"is even")
	    else:
	        print (a, " is odd ")
	 
	    return "thank you"
	 
	def goat(a,b,c):
	    max = a
	    if (max < b):
	        max=b
	    if (max<c):
	        max=c
	 
	    print (max,"is the largest number")
	 
	    return "thank you "
	 
	def fac_of_ele_of_list():
	    a= eval (input("enter your list : "))
	   
	 
	    for i in range (0,len(a)):
	        fac=1
	        for j in range (1,a[i]+1):
	            fac=fac*j
	        print (a[i],"!=", fac)
	    return "thank you"
	 
	def sum_of_list():
	    a = eval (input("enter your list : "))
	    s=0
	    for i in range (0,len(a)):
	        s=s+a[i]
	    print ("sum of all the element in the list is equal to ",s )
	    return "thank you"
	 
	def goatlist():
	    a = eval (input("enter your list : "))
	    x=a[0]
	    for i in range (1,len(a)):
	        if (x<a[i]):
	            x=a[i]
	    print ("greatest element in the list is ",x)
	    return "thank you"
	 
	def swap (a,b):
	    a=a+b
	    b=a-b
	    a=a-b
	    print ("after swap 1st number is equal to",a)
	    print ("after swap 2nd number is equal to",b)
	    return "thank you"
	 
	def s_i(p,r,t):
	    si=p*r*t/100
	    print ("simple interest = ",si)
	    return 'thank you'
	 
	def dist_sale(p,cp):
	    d = cp*p/100
	    print("discount = ",d)
	    print('selling price = ',cp-d)
	    return "thank you"
	 
	def temp(f):
	    c=(f-32)/9*5
	    print ("temperture in centigrade = ",c)
	 
	 
	x = 0
	n = 0
	while ( n != 5):
	 
	    print ("-----------------------")
	    print ("|    programe list    |")
	    print ("-----------------------")
	    print ("|1.basic programe     |")
	    print ("|2.condition programe |")
	    print ("|3.looping programe   |")
	    print ("|4.list programe      |")
	    print ("|5.exit               |")
	    print ("-----------------------")
	    print ()
	 
	    n = int (input ("enter your choice : "))
	    if (n==1):
	        print ("-------------------------")
	        print ("|   basic programe      |")
	        print ("-------------------------")
	        print ("|1.swap                 |")
	        print ("|2.simple interest      |")
	        print ("|3.discount in sale     |")
	        print ("|4.temp programe(f to c)|")
	        print ("|5.exit                 |")
	        print ("-------------------------")
	        print ()
	        x = int (input("enter your choice : "))
	        if (x==1):
	            a = int(input("enter ist number "))
	            b = int(input("enter 2nd number "))
	            print (swap(a,b))
	 
	        if (x==2):
	            p = int(input("enter princple amount "))
	            r = int(input("enter rate of interest "))
	            t = int(input("enter time period "))
	            print (s_i(p,r,t))
	 
	        if (x==3):
	            cp = int (input ("enter cost price "))
	            d = int (input("enter discount % :"))
	            print (dist_sale(d,cp))
	 
	        if (x==4):
	            f = int (input("enter tempreture in fahrenheit "))
	            print (temp(f))
	       
	        if(x>5):
	            print ("please enter a valid index")
	            print ()
	 
	        if (x==5):
	            print ("thank you")
	            print ()
	       
	 
	    if (n==2):
	        print ("------------------------")
	        print ("| condition programe   |")
	        print ("------------------------")
	        print ("|1.odd even            |")
	        print ("|2.biggest in 3 number |")
	        print ("|3.leap year           |")
	        print ("|4.exit                |")
	        print ("------------------------")
	        print ()
	        x = int (input("enter your choice : "))
	        if (x==1):
	            a = int(input("enter your number "))    
	            print (odd_even(a))
	 
	        if (x==2):
	            p = int(input("enter your 1st number "))
	            r = int(input("enter your 2nd number "))
	            t = int(input("enter your 3rd number "))
	            print (goat(p,r,t))
	 
	        if (x==3):
	            d = int (input("enter your year :"))
	            print (leap_year(d))
	 
	        if(x>4):
	            print ("please enter a valid index")
	            print ()
	 
	        if (x==4):
	            print ("thank you")
	            print ()
	 
	    if (n==3):
	        print ("-----------------------")
	        print ("|  looping programe   |")
	        print ("-----------------------")
	        print ("|1.fibonacci          |")
	        print ("|2.armstrong          |")
	        print ("|3.prime number       |")
	        print ("|4.perfect            |")
	        print ("|5.palindrome         |")
	        print ("|6.exit               |")
	        print ("-----------------------")
	        print ()
	        x = int (input("enter your choice : "))
	        if (x==1):
	            m = int(input("enter number of terms of the series : "))
	           
	            print (fibonacci(m))
	 
	        if (x==2):
	            p = int(input("enter your number : "))
	           
	            print (armstrong(p))
	 
	        if (x==3):
	            p = int(input("enter your number : "))
	           
	            print (prime(p))
	 
	        if (x==4):
	            p = int(input("enter your number : "))
	           
	            print (perfect(p))
	       
	        if (x==5):
	             p = int(input("enter your number : "))
	           
	             print (palindrome(p))
	       
	        if(x>6):
	            print ("please enter a valid index")
	            print ()
	 
	        if (x==6):
	            print ("thank you")
	            print ()
	       
	   
	    if (n==4):
	        print ("-----------------------")
	        print ("|    list programe    |")
	        print ("-----------------------")
	        print ("|1.biggest element    |")
	        print ("|2.sum of elements    |")
	        print ("|3.factorai of each   |")
	        print ("| list element        |")
	        print ("|4.exit               |")
	        print ("-----------------------")
	        print ()
	        x = int (input("enter your choice : "))
	        if (x==1):
	            print (goatlist())
	 
	        if (x==2):
	            print (sum_of_list())
	        if (x==3):
	            print (fac_of_ele_of_list())
	 
	        if(x>4):
	            print ("please enter a valid index")
	            print ()
	 
	        if (x==4):
	            print ("thank you")
	            print ()
	 
	 
	    if(n>5):
	        print ("please enter a valid index")
	        print ()
	 
	    time.sleep(4)
	    os.system("cls")
	 
	if (n==5):
	    print ("thank you")
	    print ()
	    time.sleep(2)
	    os.system("cls")

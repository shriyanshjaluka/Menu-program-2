# Menu-program-2
# Happy diwali 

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
	    print ("|2.condition

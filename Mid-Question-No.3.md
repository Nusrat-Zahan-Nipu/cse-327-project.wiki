# Code
**PHP**


<!DOCTYPE HTML>

<html>

	<head>
		<title>   PHP   </title>

	</head>

	<body>
	<?php

	class Math{

}
        function Constructor() {
		$object = new Math;
	
	}


	function CheckOddPrime(int $N) : bool
	{
        $Flag=0;
	if($N==0 || $N==1){
	return false ;
	}
	else{
	for($i=2;$i<= $N/2;$i++){
	if($N%$i==0){
	$Flag=1;
	return false ;
	}
	}
	if($Flag==0) {
	return true ;
	}
	}//end of else
	return false;
	}
	
	function MaximumElement(int $Num1 , int $Num2 , int $Num3) : int
	{
	if($Num1 > $Num2 && $Num1 > $Num3)
	return $Num1;
	if($Num2 > $Num1 && $Num2 > $Num3)
	return $Num2;
	if($Num3 > $Num1 && $Num3 > $Num2)
	return $Num3;
	return 0;
	}


	echo  (CheckOddPrime(7));	echo "<br>";
	echo  (CheckOddPrime(1));	echo "<br>";


	echo(MaximumElement(3,6,2));	echo "<br>";
	echo(MaximumElement(9,1,4));	echo "<br>";
	echo(MaximumElement(3,6,8));	echo "<br>";



	?>
	


	</body>


</html>



JAVA

import java.util.Scanner;


public class Math {
	
	
		   void Constructor() {
			   Math M = new Math();
		   }

	       static boolean CheckOddPrime(int n){  
			  int i,flag=0;      
	    
			  if(n==0|| n==1 || n==2){  
			   return false ;      
			  }
			  else{  
			   for(i=2;i<=n/2;i++){      
			    if(n%i==0){      
			     flag=1;
			     return false ;     
			    }      
			   }      
			   if(flag==0)  {
				   return true ;
				   }  
			  }//end of else  
			return false;
			} 
	       
			static int MaximumElement(int Num1 , int Num2 , int Num3) {
				
				if(Num1 > Num2 && Num1 > Num3)
					return Num1;
				if(Num2 > Num1 && Num2 > Num3)
					return Num2;
				if(Num3 > Num1 && Num3 > Num2)
					return Num3;
				return 0;
				   
			}
			 public static void main(String args[]){    
				 System.out.println(CheckOddPrime(1));  
				 System.out.println(CheckOddPrime(2));  
				 System.out.println(CheckOddPrime(5));  
				 System.out.println(CheckOddPrime(8));
				 System.out.println(MaximumElement(3,6,2));
				 System.out.println(MaximumElement(9,1,4));
				 System.out.println(MaximumElement(3,6,8));
			}    
			}


<!DOCTYPE html>
<html>
<head>	
	<title> Mid Question No.3 </title>
</head>

<body>
	<h1>Documentation </h1>





	<p> <font size = 5 > In this  program the user will be able to know the odd prime numbers and the maximum number 

from the given three numbers. </p>
	<p> Odd prime checking :  If the user puts an integer value in the CheckOddPrime(…..) function, then,  this method 

will return true or false whether the number is odd prime or not. The return type is boolean, so, the user will get 

true/false result. </p>
	<p> Maximum number checking : Here , the user can see the maximum number. If the user put three value in the   

MaximumElement(… , … , …)  function then it will show the highest number from that numbers. The user have to put three 

numbers then this method will give the max number. </p> </font>



</body>
</html>


# Code
**PHP**

<!DOCTYPE HTML>

<html>

	<head>
		<title>   PHP   </title>

	</head>

	<body>
	<?php

	class math{

}
        function constructor() {
		$object = new math;
	
	}


	function checkOddPrime(int $n) : bool      /**it is checking the odd prime number */
	{
        $flag=0;
	if($n==0 || $n==1){      
	return false ;
	}
	else{
	for($i=2;$i<= $n/2;$i++){     /** if the number is divided by any number except 1 and that number then it is not prime*/
	if($n%$i==0){
	$flag=1;
	return false ;
	}
	}
	if($flag==0) {
	return true ;
	}
	}//end of else
	}
	
	function maximumElement(int $num1 , int $num2 , int $num3) : int   /**it is checking the maximum number */
	{
	if($num1 > $num2 && $num1 > $num3)          /** if num1 is greater then num2 and num3, then the output is num1 */
	return $num1;
	if($num2 > $num1 && $num2 > $num3)         /** if num2 is greater then num1 and num3, then the output is num2 */
	return $num2;
	if($num3 > $num1 && $num3 > $num2)         /** if num3 is greater then num1 and num2, then the output is num3 */
	return $num3;
	return 0;
	}


	echo  (checkOddPrime(7));	echo "<br>";
	echo  (checkOddPrime(1));	echo "<br>";


	echo(maximumElement(3,6,2));	echo "<br>";
	echo(maximumElement(9,1,4));	echo "<br>";
	echo(maximumElement(3,6,8));	echo "<br>";



	?>
	


	</body>


</html>



JAVA

import java.util.Scanner;


public class math {
	
	
		   void constructor() {
			   math m = new math();
		   }

	       static boolean checkOddPrime(int n){  
			  int i,flag=0;      
	    
			  if(n==0|| n==1){  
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
	       
			static int maximumElement(int num1 , int num2 , int num3) {
				
				if(num1 > num2 && num1 > num3)
					return num1;
				if(num2 > num1 && num2 > num3)
					return num2;
				if(num3 > num1 && num3 > num2)
					return num3;
				return 0;
				   
			}
			 public static void main(String args[]){    
				 System.out.println(checkOddPrime(1));  
				 System.out.println(checkOddPrime(2));  
				 System.out.println(checkOddPrime(5));  
				 System.out.println(checkOddPrime(8));
				 System.out.println(maximumElement(3,6,2));
				 System.out.println(maximumElement(9,1,4));
				 System.out.println(maximumElement(3,6,8));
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



 
abstract class A

{

 abstract void mysystem();

 public void normal()

 {

  System.out.println("this is correct method");

 }  

}

class B extends A

{

 void mysystem()

 {

  System.out.println("this is mysystem."); 

 }

 public static void main(String[] args)

 {

  B b=new B();

  b.mysystem();

  b.normal();

 }
}

package assigmnt3;


interface math{

    
    double radius (int r, double p);
   
}

class ex implements math{

    @Override

  public double radius (int r, double p){

   // System.out.println(p*r*r);

    // System.out.println(p*r*r);

return p*r*r;
  }
 
}

public class Assigmnt3 {
    
    public static void main(String[] args) {

        ex circl = new  ex();

      System.out.println ( circl.radius(5, 3.14));

      System.out.println ( circl.radius(3, 3.14));

        
    }
    
}

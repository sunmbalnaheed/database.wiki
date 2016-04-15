
package sortarray;

public class Sortarray {

    public int[] arr1;

    public Sortarray(int[] a){

    this.arr1=a;

}

public void display(){

    System.out.println("\n array ");

    for(int i=0;i<this.arr1.length;i++)

    {

        System.out.print(this.arr1[i] + "  ");

    }

}

public void sortarraymethd()

{

    for(int i=0;i<arr1.length;i++)

    {

     for(int j=i+1;j<arr1.length;j++)

    {

        int temp;

        if(arr1[i]>arr1[j])

        {

            temp=arr1[i];

            arr1[i]=arr1[j];

            arr1[j]=temp;

        }

    }

    }

}


public static void main(String[] args) {

int[] a={9,0,2,3,1,6,7,8,4,5};

Sortarray srt=new Sortarray(a);

 System.out.println("\n array before sorting");

srt.display();

 System.out.println("\n array after sorting");

srt.sortarraymethd();

srt.display();

}

}

   
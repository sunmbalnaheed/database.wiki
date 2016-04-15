package stackJava1;

public class StackJava {

    public int[] stack1=new int[10];
    

    public int top;


public StackJava(){

    this.top=-1;

}

public int isFull(){

    if(this.top==10-1) {

        return 1;

    }

    else {

        return 0;

    }

}

public int isEmpty(){

    if(this.top==-1)
 
    {

        return 1;

    }

    else
 
    {

        return 0;

    }

}

public void push(int n)

{

    if(isFull()==1) 

    {

        System.out.println("stack is full no space");

    }

    else

    {

        this.top=this.top+1;

        stack1[this.top]=n;

    }

}

public void display(){

    if(isEmpty()==1)

    {

        System.out.println("stack is empty no any element");

    }

    else

    {

        System.out.println("\n display the elements of stack:");

        for(int c=this.top;c>=0;c--) {

            System.out.print(stack1[c] + " ");

        }

        System.out.println();

    }

}

public int pop(){

    int n = 0;

    if(isEmpty()==1)

    {

        System.out.print("stack is empty, not allowed to pop any element");

    }

    else

    {

        System.out.print("pop element in stack=");

        n=this.stack1[this.top];

        this.top=this.top-1;

        System.out.println(n + " ");

    }

    return n;

}

public static void main(String[] args)

{

    StackJava st=new StackJava();

    st.push(4);

    st.push(2);

     st.push(3);

    st.push(1);

    st.push(6);

    st.push(7);

    st.push(5);

    st.display();

    st.pop();

    st.pop();

    st.pop();

    st.display();

}

}
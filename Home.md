import java.util.Scanner;
public class Main {
    public static void main(String[] args) {

        double boy,kilo,endeks;

        Scanner inp=new Scanner(System.in);
                System.out.print("boyunuzu giriniz:");
                 boy=inp.nextDouble();
                System.out.print("kilonuzu giriniz:");
                 kilo=inp.nextDouble();

endeks=kilo/(boy*boy);
        System.out.print("vücut kitle endeksiniz:"+endeks);


    }
    }

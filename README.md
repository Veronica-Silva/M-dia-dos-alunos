import java.util.Locale;
import java.util.Scanner;


public class Main {
	
	public static void main(String[] args) {

		Locale.setDefault (Locale.US);
		Scanner sc = new Scanner(System.in);
		System.out.printf ("Nome do aluno: ");
		String nome = sc.next();
		
		System.out.printf ("Nota um: ");
		Double notaum = sc.nextDouble();
		
		System.out.printf("Nota dois: ");	
		Double notadois = sc.nextDouble ();
		
		double media = ((notaum + notadois) / 2);
		System.out.printf("Média: ");
		System.out.println (media);
		
		System.out.println (" ");
		System.out.println ("Aprovado");
		sc.close();
	}
	}

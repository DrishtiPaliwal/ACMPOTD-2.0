
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int fact = 1;

        for (int i = 1; i <= n; i++) {
            fact *= i;
        }

        System.out.println(fact);
        sc.close();
    }
}



<img width="1918" height="255" alt="image" src="https://github.com/user-attachments/assets/4826b3bf-3288-41eb-978c-798675b55e36" />

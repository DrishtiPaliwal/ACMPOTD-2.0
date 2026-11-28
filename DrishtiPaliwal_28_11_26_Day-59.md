
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        long n = sc.nextLong();
        long k = sc.nextLong();

        long oddCount = (n + 1) / 2;

        if (k <= oddCount) {
            System.out.println(2 * k - 1);
        } else {
            System.out.println(2 * (k - oddCount));
        }

        sc.close();
    }
}

<img width="1918" height="266" alt="image" src="https://github.com/user-attachments/assets/30ac7a06-2a8a-4877-b7bd-be620c97e237" />

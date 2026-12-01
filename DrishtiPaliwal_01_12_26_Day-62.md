My approach is storing keyboard letters in string and checking index of the letter in given string according to keyboard string.
then if right then -1 the index value and store in ans string else left then +1 and store.

CODE:-

import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        char direction = sc.nextLine().charAt(0);
        String s = sc.nextLine();

        String keyboard = "qwertyuiopasdfghjkl;zxcvbnm,./";

        StringBuilder result = new StringBuilder();

        for (int i = 0; i < s.length(); i++) {
            int index = keyboard.indexOf(s.charAt(i));

            if (direction == 'R') {
                result.append(keyboard.charAt(index - 1));
            } else {
                result.append(keyboard.charAt(index + 1));
            }
        }

        System.out.println(result);

        sc.close();
    }
}


<img width="1848" height="234" alt="image" src="https://github.com/user-attachments/assets/4ef51f19-b6f3-4d45-922a-fd84534e9260" />

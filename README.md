# Unique-Element-in-an-Array
package Array;
import java.util.*;

public class UniqueElement {
    static int UniqueElementt(int[] arr) {
        int n = arr.length;

        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                if (arr[i] == arr[j]) {
                    arr[i] = -1;  // mark duplicate
                    arr[j] = -1;
                }
            }
        }

        int ans = -1;
        for (int i = 0; i < n; i++) {
            if (arr[i] != -1) {   // unique element bacha
                ans = arr[i];
            }
        }
        return ans;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.println("Enter size of array");
        int n = sc.nextInt();
        int[] arr = new int[n];

        System.out.println("Enter elements:");
        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        System.out.println("Unique element is: " + UniqueElement.UniqueElementt(arr));
    }
}

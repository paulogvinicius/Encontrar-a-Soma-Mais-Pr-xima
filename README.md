---

## 💻 Exercícios e Implementações

### 1. Caso Base: Soma Mais Próxima
Retorna o valor da soma dos 3 elementos que mais se aproxima de `target`.

```java
import java.util.Arrays;

public class Solution1_Base {
    public int threeSumClosest(int[] nums, int target) {
        Arrays.sort(nums);
        int closestSum = nums[0] + nums[1] + nums[2];

        for (int i = 0; i < nums.length - 2; i++) {
            int left = i + 1;
            int right = nums.length - 1;

            while (left < right) {
                int currentSum = nums[i] + nums[left] + nums[right];

                if (Math.abs(target - currentSum) < Math.abs(target - closestSum)) {
                    closestSum = currentSum;
                }

                if (currentSum < target) {
                    left++;
                } else if (currentSum > target) {
                    right--;
                } else {
                    return currentSum; // Diferença zero
                }
            }
        }
        return closestSum;
    }
}

数组链表

```cpp
int[] nums = new int[]{0,1,3};
int[] nums = {1,2,3,4};
int arr[]=new int[20];
```

随机生产数组：

```cpp
//数组的赋值与遍历输出
for (int i = 0; i < arr.length; i++) {
    arr[i]=(int)(Math.random()*50);
    System.out.print(arr[i]+" ");
}
```

链表

```java

class ListNode {
    int val;
    ListNode next = null;
    ListNode(int val) {
        this.val = val;
    }
}
```

二叉树结构

```cpp
public class TreeNode {
    int val;
    TreeNode left;
    TreeNode right;
    TreeNode() {}
    TreeNode(int val) { this.val = val; }
    TreeNode(int val, TreeNode left, TreeNode right) {
        this.val = val;
        this.left = left;
        this.right = right;
    }
}
```
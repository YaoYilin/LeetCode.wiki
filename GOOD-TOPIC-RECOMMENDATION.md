## 位运算 ##
### [136. 只出现一次的数字](https://leetcode-cn.com/problems/single-number/description/)
> 	给定一个非空整数数组，除了某个元素只出现一次以外，其余每个元素均出现两次。找出那个只出现了一次的元素。
	
	说明：
	你的算法应该具有线性时间复杂度。 你可以不使用额外空间来实现吗？
**示例 1:**
	
	输入: [2,2,1]
	输出: 1
**示例 2:**
	
	输入: [4,1,2,1,2]
	输出: 4

 
> 

	public int SingleNumber(int[] nums)
	{
	    int res = nums[0];
	    for(int i = 1; i < nums.Length; i++)
	    {
	        res ^= nums[i];
	    }
	    return res;
	}

  异或是一个“半加器”，也就是不带进位的二进制运算，普遍用于加密解密上。我们发现1⊕0 = 1，1⊕1 = 0，当a⊕b以后再⊕a，结果还是b。所以上面题目中说，除了某个元素，其他元素均出现两次，我们利用异或的特点，找到了只出现一次的元素。


### [191. 位1的个数](https://leetcode-cn.com/problems/number-of-1-bits/description/)


> 编写一个函数，输入是一个无符号整数，返回其二进制表达式中数字位数为 ‘1’ 的个数（也被称为[汉明重量](https://baike.baidu.com/item/%E6%B1%89%E6%98%8E%E9%87%8D%E9%87%8F)）。

**示例 1:**

	输入: 11
	输出: 3
	解释: 整数 11 的二进制表示为 00000000000000000000000000001011
 

**示例 2:**

	输入: 128
	输出: 1
	
	
	解释: 整数 128 的二进制表示为 00000000000000000000000010000000

> 

	public static int HammingWeight(uint n)
	{
	    int c = 0;
	    while(n > 0)
	    {
	        n &= (n - 1);
	        c++;
	    }
	    return c;
	}

    
> 

  `n - 1`实际上是在将从低位到高位最后面的一个1的那一位到最低位取反，即`101100 - 1 = 101011`。减1操作之后再与上自己，这样就把最后是1的位以及其后面的所有位置为0。当`n = 0`的时候，说明全部遍历完为1的位。



### [231. 2的幂](https://leetcode-cn.com/problems/power-of-two/description/)



> 给定一个整数，编写一个函数来判断它是否是 2 的幂次方。

**示例 1:**

	输入: 1
	输出: true
	解释: 2^0 = 1
**示例 2:**

	输入: 16
	输出: true
	解释: 2^4 = 16
**示例 3:**

	输入: 218
	输出: false
  

>  
  
	public bool IsPowerOfTwo(int n)
	{
	     return n > 0 && (n & (n - 1)) == 0;
 	}

> 

  我们把2的幂次方的数用2进制表示出来会发现，所有的2的幂次方都只包含1个1，我们可以利用此原理来判定是否是2的幂次方（想一想左移操作`<<`，1左移1位实际上就是乘以2，再左移2位就是再乘以2）。`(n & (n - 1)) == 0`原理同【汉明重量】。

### [342. 4的幂](https://leetcode-cn.com/problems/power-of-four/description/)

> 给定一个整数 (32位有符整数型)，请写出一个函数来检验它是否是4的幂。
> 
> 示例:
> 当 num = 16 时 ，返回 true 。 当 num = 5时，返回 false。
> 
> 问题进阶：你能不使用循环/递归来解决这个问题吗？

	public bool IsPowerOfFour(int num)
	{
	    return (((num - 1) & num) == 0) && ((num & 0x55555555) != 0);
	}

  如果是4的幂，那一定是2的幂，因此`((num - 1) & num) == 0)`是表示是2的幂，我们把`0x55555555`转换成2进制看一下，是`1010101010101010101010101010101`。4的次幂实际上是2^2n次幂，也就是1左移2n次幂，所以奇数位为1偶数位为0即是`0x55555555`（1左移2n位，结果所在的位是2n + 1，在奇数位上）。因此`(num & 0x55555555) != 0`表示的是2进制的“1”在奇数位上。

----
## 链表 ##

### [160. 相交链表](https://leetcode-cn.com/problems/intersection-of-two-linked-lists/description/)


> 编写一个程序，找到两个单链表相交的起始节点。





> **例如，下面的两个链表：**

> 	A:          a1 → a2
> 	                   ↘
> 	                     c1 → c2 → c3
> 	                   ↗            
> 	B:     b1 → b2 → b3
在节点 c1 开始相交。
> 
> 
> 注意：
> 
> 如果两个链表没有交点，返回 null.
> 在返回结果后，两个链表仍须保持原有的结构。
> 可假定整个链表结构中没有循环。
> 程序尽量满足 O(n) 时间复杂度，且仅用 O(1) 内存。

	public ListNode GetIntersectionNode(ListNode headA, ListNode headB)
	{
	    if(headA == null || headB == null)
	        return null;
	
	    ListNode a = headA, b = headB;
	
	    while(a != b)
	    {
	        a = a == null ? headB : a.next;
	        b = b == null ? headA : b.next;
	    }
	    return a;
	}
  
  原理很简单，`len(A + B) = len(B + A)`，所以A链表接在B链表后面为链表1，B链表接在A链表后面为链表2，链表1和链表2的长度相同，同时开始遍历，定能找到相同的节点(如果不存在则循环停止在`a == b == null`)。（如果不理解的话就按上面的例子画一下试试）


---

## 栈 ##

### [227. 基本计算器II](https://leetcode-cn.com/problems/basic-calculator-ii/description/) ###

> 实现一个基本的计算器来计算一个简单的字符串表达式的值。

> 字符串表达式仅包含非负整数，`+`， `-` ，`*`，`/` 四种运算符和`空格`。 整数除法仅保留整数部分。

**示例 1:**

	输入: "3+2*2"
	输出: 7
**示例 2:**

	输入: " 3/2 "
	输出: 1
**示例 3:**

	输入: " 3+5 / 2 "
	输出: 5

> 

	说明：
	你可以假设所给定的表达式都是有效的。
	请不要使用内置的库函数 eval。

> 

	public int Calculate(string s)
	{
	    if(string.IsNullOrWhiteSpace(s))
	        return 0;
	
	    s += "+0";
	    Stack<int> nums = new Stack<int>();
	
	    int n = 0;
	    char symbol = '+';
	    for(int i = 0; i < s.Length; i++)
	    {
	        char c = s[i];
	        if(c == ' ')
	            continue;
	
	        if(char.IsDigit(c))
	            n = (c - '0') + n * 10;
	        else
	        {
	            if(symbol == '+')
	                nums.Push(n);
	            else if(symbol == '-')
	                nums.Push(-n);
	            else if(symbol == '*')
	                nums.Push(nums.Pop() * n);
	            else if(symbol == '/')
	                nums.Push(nums.Pop() / n);
	            n = 0;
	            symbol = c;
	        }
	    }
	
	    int res = 0;
	    foreach(var num in nums)
	        res += num;
	
	    return res;
	}

  我们从低位到高位遍历字符串，如果是数字，将字符串转成数字，然后当碰到计算符号是`+`或者`-`的时候压栈，当遇到`*`或者`/`的时候，与栈顶的值计算完再压栈，最后把栈里的数字相加，即得到结果。需要注意的两点，第一，字符串转数字的时候，不要忘了是`c - '0'`，减去0的ASCII码；第二，符号为`-`的时候，压栈要压成`-n`。

---
## 树 ##
### [226. 翻转二叉树](https://leetcode-cn.com/problems/invert-binary-tree/description/)

> 	翻转一棵二叉树。
	示例：
	输入：
	     4
	   /   \
	  2     7
	 / \   / \
	1   3 6   9
	输出：
	 	 4
	   /   \
	  7     2
	 / \   / \
	9   6 3   1


	public TreeNode InvertTree(TreeNode root)
	{
	    if(root == null)
	        return null;
	    var tree = root.left;
	    root.left = root.right;
	    root.right = tree;
	    InvertTree(root.left);
	    InvertTree(root.right);
	    return root;
	}

  主要的思想就是缓存左节点，把右节点赋给左节点，缓存再赋给左节点，有点类似交换两个变量a、b的值。然后继续向子节点递归即可。

---

## 数学 ##
### [172. 阶乘后的零](https://leetcode-cn.com/problems/factorial-trailing-zeroes/description/)



> 给定一个整数 n，返回 n! 结果尾数中零的数量。

**示例 1:**
	
	输入: 3
	输出: 0
	解释: 3! = 6, 尾数中没有零。
**示例 2:**
	
	输入: 5
	输出: 1
	解释: 5! = 120, 尾数中有 1 个零.
> 

	说明: 你算法的时间复杂度应为 O(log n) 。
>     

	public int TrailingZeroes(int n)
	{
	    if(n < 5)
	        return 0;
	    return n / 5 + TrailingZeroes(n / 5);
	}
  当 `0 < n < 5`的时候， `f(n!) = 0`。当`n >= 5`的时候`f(n!) = k + f(k)`，其中`k = n / 5`。
  其实这道题的实质就是在找有1~n中多少个5的因子（比如10 = 2 * 5， 10中也包含1个5）。

### [326. 3的幂](https://leetcode-cn.com/problems/power-of-three/description/)


> 给定一个整数，写一个函数来判断它是否是 3 的幂次方。

**示例 1:**

	输入: 27
	输出: true
**示例 2:**

	输入: 0
	输出: false
**示例 3:**

	输入: 9
	输出: true
**示例 4:**

	输入: 45
	输出: false
    
> 

	进阶：
	你能不使用循环或者递归来完成本题吗？

> 

	public bool IsPowerOfThree(int n)
	{
	    return (n > 0 && 1162261467 % n == 0);
	}
  1162261467是int类型中3的幂的最大的。






---
## Static vs. Non-Static Method
* a static method can be called without creating an object of the class

   ```
   class Numbers {
      public static void main(String[] args) {
         int smallerNumber = Math.min(3, 10);
         System.out.println(smallerNumber);
      }
   }
   ```
* a non-static method requires an object of the class is created
* the non-static method is then called on the object

   ```
   class Numbers {
      int firstNumber;
      int secondNumber;

      public Numbers(int num1, int num2) {
         firstNumber = num1;
         secondNumber = num2;
      }

      public int returnSum() {
         return firstNumber + secondNumber;
      }

      public static void main(String[] args) {
         Numbers myNumbers = new Numbers(2, 5);
         int sum = myNumbers.returnSum();
         System.out.println(sum);
      }
   }
   ```

## Math class
* Every method in the math class is static

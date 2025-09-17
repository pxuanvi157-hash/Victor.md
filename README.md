# Victor.md
import java.util.Scanner;
public class summer
{
    public static void main(String[] args)
    {
        Scanner input = new Scanner(System.in);
        System.out.print("Enter x:"); int x = input.nextInt();
        System.out.print("Enter y:"); int y = input.nextInt();
        if (x<y)
        {
            int z = x - y;
            int total = 0;
            for (int i = x; i <= y; i++)
            {
                total += i;
            }
            System.out.printf("The sum is %s", total);
        }
        else
        {
            System.out.print("error");
        }

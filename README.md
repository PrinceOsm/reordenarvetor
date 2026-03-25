# reordenarvetor


import org.w3c.dom.ls.LSOutput;

//TIP To <b>Run</b> code, press <shortcut actionId="Run"/> or
// click the <icon src="AllIcons.Actions.Execute"/> icon in the gutter.
public class Main {
    public static void main(String[] args) {

        int[]v = {1, 4, 6, 8, 2, 7, 9, 10, 3, 5};
        int pos = 0;

        for(int j = v.length - 1; j >= 0; j--) {
            for (int i = 0; i <= j; i++) {
                if (v[i] > v[pos]) {
                    pos = i;
                }
            }
            System.out.println("Trocando "+v[j]+" com "+v[pos]);
            int temp = v[j];
            v[j] = v[pos];
            v[pos] = temp;
            pos = 0;
        }

        for(int i = 0; i < v.length; i++){
            System.out.print(v[i]+" ");
        }
        // System.out.println("Posição do vetor em que está o maior elemento é " + pos );


    }
}
/*
{1, 4, 6, 8, 2, 7, 9, 10, 3, 5}
{1, 4, 6, 8, 2, 7, 9, 5, 3, 10}
{1, 4, 6, 8, 2, 7, 3, 5, 9, 10}
{1, 4, 6, 5, 2, 7, 3, 8, 9, 10}
{1, 4, 6, 5, 2, 3, 7, 8, 9, 10}
{1, 4, 3, 5, 2, 6, 7, 8, 9, 10}
{1, 4, 3, 2, 5, 6, 7, 8, 9, 10}
{1, 2, 3, 4, 5, 6, 7, 8, 9, 10}
 */

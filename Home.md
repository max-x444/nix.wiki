Welcome to the nix wiki!
<h1> Быстрая сортировка (Quick sort) </h1>
<h2> Как работает быстрая сортировка в Java </h2>
<h3> Пошаговое описание алгоритма сортировки: </h3>
<p>1. Выбираем опорный элемент из массива. Как правило, это средний элемент.</p>
<p>2. Делим массив на 2 подмассива. Элементы, которые меньше опорного, и элементы, которые больше опорного.</p>
<p>3. Рекурсивно применяем сортировку к обоим подмассивам.</p>
<p> В результате массивы будут делиться до тех пор, пока не останется один элемент, который потом отсортируется. </p>
<h2> Сложность алгоритма </h2>
<p> В среднем сортировка в Java выполняется за время O(n logn), причём точная скорость зависит от выбора опорного элемента. </p>
<h2> Визуальное отображение </h2>
<h3> Анализ алгоритма быстрой сортировки </h3>
<p> Исходный массив: </p>

![This is an image](http://java-master.com/wp-content/uploads/2017/06/1.png)
<p> Выбор опорного элемента. В данном случае мы взяли первый элемент 3 </p>

![This is an image](http://java-master.com/wp-content/uploads/2017/06/2.png)
<p> Разбиваем массив на подмассивы: те, что больше 3 и те, что меньше 3 </p>

![This is an image](http://java-master.com/wp-content/uploads/2017/06/3.png)
<p> Проделаем то же самое с левым подмассивом </p>

![This is an image](http://java-master.com/wp-content/uploads/2017/06/4.png)
<p> Выбор опорного элемента </p>

![This is an image](http://java-master.com/wp-content/uploads/2017/06/5.png)
<p> Разбиение на подмассивы </p>

![This is an image](http://java-master.com/wp-content/uploads/2017/06/6.png)
<p> Выбираем опорный компонент и выполняем разбиение на подмассивы. Проделываем это, пока в подмассиве не останется один элемент. </p>

![This is an image](http://java-master.com/wp-content/uploads/2017/06/7.png)
<p> Левая часть отсортирована. То же делается и для правой части, начиная от опорного элемента 3. </p>
<h2> Реализация на Java </h2>

```ruby
import java.util.Arrays;

public class QuickSort {
    public static void quickSort(int[] array, int low, int high) {
        // end execution if array length is 0
        if (array.length == 0) {
            return;
        }

        // end execution if there is nothing left to share
        if (low >= high) {
            return;
        }

        // select a reference element
        int middle = low + (high - low) / 2;
        int referenceElement = array[middle];

        // divide into sub-arrays, which is larger and smaller than the reference element
        int i = low;
        int j = high;
        while (i <= j) {
            while (array[i] < referenceElement) {
                i++;
            }

            while (array[j] > referenceElement) {
                j--;
            }

            // swap elements
            if (i <= j) {
                int temp = array[i];
                array[i] = array[j];
                array[j] = temp;
                i++;
                j--;
            }
        }

        // call recursion to sort left and right side
        if (low < j) {
            quickSort(array, low, j);
        }

        if (high > i) {
            quickSort(array, i, high);
        }
    }

    public static void main(String[] args) {
        int[] array = {8, 0, 4, 7, 3, 7, 10, 12, -3};
        System.out.println("It was");
        System.out.println(Arrays.toString(array));

        int low = 0;
        int high = array.length - 1;

        quickSort(array, low, high);
        System.out.println("It became");
        System.out.println(Arrays.toString(array));
    }
}
```
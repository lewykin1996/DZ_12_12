#include <iostream>

using namespace std;

int countGreater(int arr[], int size, int point)
{
    int left = 0;
    int right = size;

    // Бинарный поиск первого элемента > point
    while (left < right)
    {
        int mid = left + (right - left) / 2;

        if (arr[mid] <= point)
        {
            left = mid + 1;
        }
        else
        {
            right = mid;
        }
    }

    // left — индекс первого элемента > point
    return size - left;
}

int main()
{
    int arr[] = {14, 16, 19, 32, 32, 32, 56, 69, 72};
    int size = sizeof(arr) / sizeof(arr[0]);

    int point;

    cout << "Введите точку отсчёта: ";
    cin >> point;

    int result = countGreater(arr, size, point);

    cout << "Количество элементов в массиве больших, чем "
         << point << ": " << result << endl;

    return 0;
}

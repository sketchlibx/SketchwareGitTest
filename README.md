#include <stdio.h>

int main()
{
    int i, n;

    printf("Enter n: ");
    scanf("%d", &n);

    printf("Even numbers:\n");

    for (i = 0; i <= n; i++)
    {
        if (i % 2 == 0)
            printf("%d ", i);
    }

    return 0;
} #include <stdio.h>

int main()
{
    int i, n;

    printf("Enter n: ");
    scanf("%d", &n);

    printf("Odd numbers:\n");

    for (i = 0; i <= n; i++)
    {
        if (i % 2 != 0)
            printf("%d ", i);
    }

    return 0;
}

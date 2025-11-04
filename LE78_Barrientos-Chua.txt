#include <stdio.h>

int main (){

    int numArray;
    printf("Enter number of elements in the array: ");
    scanf("%d", &numArray);

    int numElements[numArray];
    int i;
    printf("\nEnter %d elements: \n", numArray);
    for(i = 0; i < numArray; i++) {
        scanf("%d", &numElements[i]);
    }

    int largestElement = numElements[0];
    for(i = 0; i < numArray; i++) {
        if(numElements[i] > largestElement) {
            largestElement = numElements[i];
        }
    }

    printf("The largest element is: %d\n", largestElement);

    char string[100];
    printf("\nEnter a string: ");
    getchar();
    fgets(string, sizeof(string), stdin);
    
    int numVowels = 0;
    for(i = 0; string[i] != '\0'; i++) {
        char vowel = tolower(string[i]);
    if(vowel == 'a' || vowel == 'e' || vowel == 'i' || vowel == 'o' || vowel == 'u') {
        numVowels++;
    } 
 }
   printf("The number of vowels in the string is: %d", numVowels);

    return 0;
}


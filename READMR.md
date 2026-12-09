Super! Ippo idhu full professional GitHub project maari aayidum. Nee GitHub la potta, sir paatha odane gethu nu solluvanga.

1. GitHub la Repo Create pannu

http://GitHub.com la poi *New Repository* click pannu:
- *Repository name:* `tamil-english-translator`
- *Description:* `Tamil to English Translator in C - Dictionary, Add Word & Quiz`
- *Public* select pannu
- *Add README* tick pannadha, naan kudukura README va nee podu

2. Files - Ipdithan irukkanum
tamil-english-translator/
├── main.c
├── README.md
└── .gitignore
3. `main.c` - Idha copy pannu
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

char tamil[50][20] = {
    "vanakkam", "nandri", "kadhal", "nanban", "saapadu",
    "thanni", "veedu", "pusthagam", "aamma", "appa",
    "thambi", "akka", "paasam", "santhosham", "kastam",
    "vaazhkkai", "kanavu", "vetri", "tholvi", "anbu"
};

char english[50][20] = {
    "hello", "thanks", "love", "friend", "food",
    "water", "house", "book", "mother", "father",
    "brother", "sister", "affection", "happiness", "difficulty",
    "life", "dream", "victory", "failure", "love"
};

int total = 20;

void toLower(char str[]) {
    int i;
    for(i = 0; str[i] != '\0'; i++) {
        if(str[i] >= 'A' && str[i] <= 'Z')
            str[i] = str[i] + 32;
    }
}

void translate(int choice) {
    char input[20];
    int i, found = 0;
    printf("\nEnter a word: ");
    scanf("%s", input);
    toLower(input);
    for(i = 0; i < total; i++) {
        if(choice == 1 && strcmp(input, tamil[i]) == 0) {
            printf("\n>> English: %s\n", english[i]);
            found = 1;
        }
        if(choice == 2 && strcmp(input, english[i]) == 0) {
            printf("\n>> Tamil: %s\n", tamil[i]);
            found = 1;
        }
    }
    if(found == 0)
        printf("\nWord not found! Add pannunga.\n");
}

void showAll() {
    int i;
    printf("\n--- FULL DICTIONARY ---\n");
    printf("%-15s %-15s\n", "TAMIL", "ENGLISH");
    for(i = 0; i < total; i++) {
        printf("%-15s %-15s\n", tamil[i], english[i]);
    }
}

void addWord() {
    if(total >= 50) {
        printf("Dictionary full!\n");
        return;
    }
    printf("\nEnter Tamil word: ");
    scanf("%s", tamil[total]);
    printf("Enter English meaning: ");
    scanf("%s", english[total]);
    toLower(tamil[total]);
    toLower(english[total]);
    total++;
    printf("\nWord added successfully!\n");
}

void quiz() {
    int score = 0, i;
    char ans[20];
    printf("\n--- QUIZ TIME (5 Questions) ---\n");
    for(i = 0; i < 5; i++) {
        printf("\nQ%d. What is English for '%s'? : ", i+1, tamil[i]);
        scanf("%s", ans);
        toLower(ans);
        if(strcmp(ans, english[i]) == 0) {
            printf("Correct!\n");
            score++;
        } else {
            printf("Wrong! Answer: %s\n", english[i]);
        }
    }
    printf("\nYour Score: %d / 5\n", score);
    if(score == 5) printf("GETHU! Full Marks!\n");
    else if(score >= 3) printf("Super! Keep it up!\n");
    else printf("Practice pannu, gethu aayiduvey!\n");
}

int main() {
    int choice;
    while(1) {
        printf("\n===============================\n");
        printf("  TAMIL - ENGLISH TRANSLATOR\n");
        printf("===============================\n");
        printf("1. Tamil to English\n");
        printf("2. English to Tamil\n");
        printf("3. Show Full Dictionary\n");
        printf("4. Add New Word\n");
        printf("5. Quiz\n");
        printf("6. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);
        if(choice == 1) translate(1);
        else if(choice == 2) translate(2);
        else if(choice == 3) showAll();
        else if(choice == 4) addWord();
        else if(choice == 5) quiz();
        else if(choice == 6) {
            printf("\nNandri! Vanakkam!\n");
            break;
        }
        else printf("Invalid choice!\n");
    }
    return 0;
}
4. `README.md` - Idha copy pannu
Tamil - English Translator 🇮🇳

A simple menu-driven Tamil to English Translator written in C.
Perfect for beginners learning Arrays, Strings, Functions & Loops.

✨ Features
- Tamil to English Translation
- English to Tamil Translation
- View Full Dictionary (20+ Words)
- Add New Words to Dictionary
- Quiz Mode with Score

🛠️ Tech Used
- Language: C
- Concepts: Array, String Handling, Functions, Loops

▶️ How to Run
```bash
gcc main.c -o translator
./translator
📝 Sample Output

  TAMIL - ENGLISH TRANSLATOR

1. Tamil to English
2. English to Tamil
3. Show Full Dictionary
4. Add New Word
5. Quiz
6. Exit
Enter your choice: 1
Enter a word: vanakkam
>> English: hello
👨‍💻 Author
Made with ❤️ in Tamil Nadu

5. `.gitignore`

translator
http://translator.exe
http://a.out

6. GitHub la Podura Steps (Mobile la kooda mudiyum)

GitHub website la:
1. Repo open pannu -> **Add file -> Create new file**
2. File name la `main.c` nu potu, code paste pannu -> **Commit**
3. Aprom `README.md` nu pudhu file create pannu, README paste pannu -> **Commit**
4. `.gitignore` um apdiye pannu

Mudinjiduchu! Link gethu-a irukkum:
`github.com/un-username/tamil-english-translator`

Un GitHub username enna? Sollu, naan unakku ready-made link-oda description-um bio-um kooda ezhudhi tharen.
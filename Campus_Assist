/*
 CampusAssist - Campus Management System
 Data Structures Project (C99)

 Data structures:
   - Student linked list + hash table
   - Book array
   - Loan records array
   - FIFO linked-list reservation queue
   - Stable priority-ordered complaint linked list

 Compile: gcc campusassist.c -o campusassist
 Run:     ./campusassist

 The program stores data in text files in the current working directory:
 students.txt, books.txt, loans.txt, reservations.txt, complaints.txt
*/

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define HASH_SIZE 101
#define MAX_BOOKS 200
#define MAX_LOANS 500
#define NAME_LEN 50
#define TITLE_LEN 60
#define TEXT_LEN 120

typedef struct Student {
    int id;
    char name[NAME_LEN];
    char department[NAME_LEN];
    float cgpa;
    struct Student *next;
    struct Student *hashNext;
} Student;

typedef struct {
    int id;
    char title[TITLE_LEN];
    char author[NAME_LEN];
    int total;
    int available;
} Book;

typedef struct {
    int studentId;
    int bookId;
} Loan;

typedef struct Reservation {
    int studentId;
    int bookId;
    struct Reservation *next;
} Reservation;

typedef struct Complaint {
    int id;
    int studentId;
    char category[NAME_LEN];
    char description[TEXT_LEN];
    int priority;                 /* 1=Critical, 2=High, 3=Medium, 4=Low */
    char status[20];              /* Pending, In Progress, Resolved */
    struct Complaint *next;
} Complaint;

static Student *studentHead = NULL;
static Student *studentHash[HASH_SIZE] = {NULL};
static Book books[MAX_BOOKS];
static int bookCount = 0;
static Loan loans[MAX_LOANS];
static int loanCount = 0;
static Reservation *resFront = NULL, *resRear = NULL;
static Complaint *complaintHead = NULL;

/* ---------- Safe input ---------- */

static void readLine(const char *prompt, char *out, size_t size) {
    int ch;
    printf("%s", prompt);
    if (fgets(out, (int)size, stdin) == NULL) {
        out[0] = '\0';
        return;
    }
    if (strchr(out, '\n') == NULL) {
        while ((ch = getchar()) != '\n' && ch != EOF) { }
    } else {
        out[strcspn(out, "\n")] = '\0';
    }
}

static int readInt(const char *prompt) {
    char buffer[100], extra;
    int value;
    for (;;) {
        readLine(prompt, buffer, sizeof(buffer));
        if (sscanf(buffer, " %d %c", &value, &extra) == 1)
            return value;
        printf("Please enter a valid whole number.\n");
    }
}

static float readFloat(const char *prompt) {
    char buffer[100], extra;
    float value;
    for (;;) {
        readLine(prompt, buffer, sizeof(buffer));
        if (sscanf(buffer, " %f %c", &value, &extra) == 1)
            return value;
        printf("Please enter a valid number.\n");
    }
}

static void pauseScreen(void) {
    char dummy[8];
    readLine("\nPress ENTER to continue...", dummy, sizeof(dummy));
}

static int validText(const char *s) {
    return s != NULL && s[0] != '\0' && strchr(s, '|') == NULL;
}

/* ---------- Lookup helpers ---------- */

static int hashIndex(int id) {
    int x = id % HASH_SIZE;
    return x < 0 ? x + HASH_SIZE : x;
}

static Student *findStudent(int id) {
    Student *p = studentHash[hashIndex(id)];
    while (p != NULL) {
        if (p->id == id) return p;
        p = p->hashNext;
    }
    return NULL;
}

static int findBookIndex(int id) {
    int i;
    for (i = 0; i < bookCount; i++)
        if (books[i].id == id) return i;
    return -1;
}

static int hasLoan(int studentId, int bookId) {
    int i;
    for (i = 0; i < loanCount; i++)
        if (loans[i].studentId == studentId &&
            loans[i].bookId == bookId) return 1;
    return 0;
}

static int hasReservation(int studentId, int bookId) {
    Reservation *p = resFront;
    while (p != NULL) {
        if ((studentId == -1 || p->studentId == studentId) &&
            (bookId == -1 || p->bookId == bookId)) return 1;
        p = p->next;
    }
    return 0;
}

/* ---------- File saving ---------- */

static void saveStudents(void) {
    FILE *fp = fopen("students.txt", "w");
    Student *p;
    if (!fp) { printf("Warning: could not save students.txt\n"); return; }
    for (p = studentHead; p; p = p->next)
        fprintf(fp, "%d|%s|%s|%.2f\n", p->id, p->name, p->department, p->cgpa);
    fclose(fp);
}

static void saveBooks(void) {
    FILE *fp = fopen("books.txt", "w");
    int i;
    if (!fp) { printf("Warning: could not save books.txt\n"); return; }
    for (i = 0; i < bookCount; i++)
        fprintf(fp, "%d|%s|%s|%d|%d\n", books[i].id, books[i].title,
                books[i].author, books[i].total, books[i].available);
    fclose(fp);
}

static void saveLoans(void) {
    FILE *fp = fopen("loans.txt", "w");
    int i;
    if (!fp) { printf("Warning: could not save loans.txt\n"); return; }
    for (i = 0; i < loanCount; i++)
        fprintf(fp, "%d|%d\n", loans[i].studentId, loans[i].bookId);
    fclose(fp);
}

static void saveReservations(void) {
    FILE *fp = fopen("reservations.txt", "w");
    Reservation *p;
    if (!fp) { printf("Warning: could not save reservations.txt\n"); return; }
    for (p = resFront; p; p = p->next)
        fprintf(fp, "%d|%d\n", p->studentId, p->bookId);
    fclose(fp);
}

static void saveComplaints(void) {
    FILE *fp = fopen("complaints.txt", "w");
    Complaint *p;
    if (!fp) { printf("Warning: could not save complaints.txt\n"); return; }
    for (p = complaintHead; p; p = p->next)
        fprintf(fp, "%d|%d|%s|%s|%d|%s\n", p->id, p->studentId,
                p->category, p->description, p->priority, p->status);
    fclose(fp);
}

/* ---------- Student management ---------- */

static int insertStudent(int id, const char *name, const char *dept, float cgpa) {
    Student *p;
    int index;
    if (id <= 0 || findStudent(id) || !validText(name) ||
        !validText(dept) || cgpa < 0.0f || cgpa > 10.0f) return 0;

    p = (Student *)malloc(sizeof(Student));
    if (!p) return 0;
    p->id = id;
    snprintf(p->name, sizeof(p->name), "%s", name);
    snprintf(p->department, sizeof(p->department), "%s", dept);
    p->cgpa = cgpa;

    p->next = studentHead;
    studentHead = p;

    index = hashIndex(id);
    p->hashNext = studentHash[index];
    studentHash[index] = p;
    return 1;
}

static void registerStudent(void) {
    int id = readInt("Student ID: ");
    char name[NAME_LEN], dept[NAME_LEN];
    float cgpa;
    readLine("Student name: ", name, sizeof(name));
    readLine("Department: ", dept, sizeof(dept));
    cgpa = readFloat("CGPA (0-10): ");
    if (insertStudent(id, name, dept, cgpa)) {
        saveStudents();
        printf("Student registered successfully.\n");
    } else {
        printf("Registration failed. Check ID, details, or duplicate ID.\n");
    }
}

static void displayStudents(void) {
    Student *p = studentHead;
    if (!p) { printf("No student records found.\n"); return; }
    printf("\n%-10s %-25s %-20s %-6s\n", "ID", "NAME", "DEPARTMENT", "CGPA");
    printf("----------------------------------------------------------------\n");
    while (p) {
        printf("%-10d %-25s %-20s %-6.2f\n",
               p->id, p->name, p->department, p->cgpa);
        p = p->next;
    }
}

static void searchStudentMenu(void) {
    int id = readInt("Enter student ID: ");
    Student *p = findStudent(id);
    if (!p) { printf("Student not found.\n"); return; }
    printf("ID: %d\nName: %s\nDepartment: %s\nCGPA: %.2f\n",
           p->id, p->name, p->department, p->cgpa);
}

static void updateStudent(void) {
    int id = readInt("Enter student ID to update: ");
    Student *p = findStudent(id);
    char name[NAME_LEN], dept[NAME_LEN];
    float cgpa;
    if (!p) { printf("Student not found.\n"); return; }
    readLine("New name: ", name, sizeof(name));
    readLine("New department: ", dept, sizeof(dept));
    cgpa = readFloat("New CGPA (0-10): ");
    if (!validText(name) || !validText(dept) || cgpa < 0 || cgpa > 10) {
        printf("Invalid details. No changes made.\n");
        return;
    }
    snprintf(p->name, sizeof(p->name), "%s", name);
    snprintf(p->department, sizeof(p->department), "%s", dept);
    p->cgpa = cgpa;
    saveStudents();
    printf("Student updated successfully.\n");
}

static void deleteStudent(void) {
    int id = readInt("Enter student ID to delete: ");
    Student *p = studentHead, *prev = NULL, *h, *hprev = NULL;
    int i;
    if (!findStudent(id)) { printf("Student not found.\n"); return; }

    for (i = 0; i < loanCount; i++) {
        if (loans[i].studentId == id) {
            printf("Cannot delete: student has an issued book.\n");
            return;
        }
    }
    if (hasReservation(id, -1)) {
        printf("Cannot delete: student has a reservation.\n");
        return;
    }
    while (p && p->id != id) { prev = p; p = p->next; }
    if (prev) prev->next = p->next;
    else studentHead = p->next;

    h = studentHash[hashIndex(id)];
    while (h && h != p) { hprev = h; h = h->hashNext; }
    if (hprev) hprev->hashNext = p->hashNext;
    else studentHash[hashIndex(id)] = p->hashNext;

    free(p);
    saveStudents();
    printf("Student deleted successfully.\n");
}

/* ---------- Book management ---------- */

static void addBook(void) {
    Book b;
    if (bookCount >= MAX_BOOKS) { printf("Book storage is full.\n"); return; }
    b.id = readInt("Book ID: ");
    if (b.id <= 0 || findBookIndex(b.id) != -1) {
        printf("Invalid or duplicate book ID.\n"); return;
    }
    readLine("Book title: ", b.title, sizeof(b.title));
    readLine("Author: ", b.author, sizeof(b.author));
    b.total = readInt("Total copies: ");
    if (!validText(b.title) || !validText(b.author) || b.total <= 0) {
        printf("Invalid book details.\n"); return;
    }
    b.available = b.total;
    books[bookCount++] = b;
    saveBooks();
    printf("Book added successfully.\n");
}

static void displayBooks(void) {
    int i;
    if (bookCount == 0) { printf("No books in catalog.\n"); return; }
    printf("\n%-8s %-28s %-20s %-8s %-10s\n",
           "ID", "TITLE", "AUTHOR", "TOTAL", "AVAILABLE");
    printf("------------------------------------------------------------------------\n");
    for (i = 0; i < bookCount; i++)
        printf("%-8d %-28s %-20s %-8d %-10d\n", books[i].id,
               books[i].title, books[i].author, books[i].total, books[i].available);
}

static void searchBook(void) {
    int id = readInt("Enter book ID: ");
    int i = findBookIndex(id);
    if (i < 0) { printf("Book not found.\n"); return; }
    printf("ID: %d\nTitle: %s\nAuthor: %s\nTotal copies: %d\nAvailable copies: %d\n",
           books[i].id, books[i].title, books[i].author,
           books[i].total, books[i].available);
}

static void updateBook(void) {
    int id = readInt("Enter book ID to update: ");
    int i = findBookIndex(id);
    char title[TITLE_LEN], author[NAME_LEN];
    int total, issued;
    if (i < 0) { printf("Book not found.\n"); return; }
    readLine("New title: ", title, sizeof(title));
    readLine("New author: ", author, sizeof(author));
    total = readInt("New total copies: ");
    issued = books[i].total - books[i].available;
    if (!validText(title) || !validText(author) || total < issued || total < 0) {
        printf("Invalid details. Total cannot be less than copies already issued.\n");
        return;
    }
    snprintf(books[i].title, sizeof(books[i].title), "%s", title);
    snprintf(books[i].author, sizeof(books[i].author), "%s", author);
    books[i].total = total;
    books[i].available = total - issued;
    saveBooks();
    printf("Book updated successfully.\n");
}

static void deleteBook(void) {
    int id = readInt("Enter book ID to delete: ");
    int i = findBookIndex(id), j;
    if (i < 0) { printf("Book not found.\n"); return; }
    for (j = 0; j < loanCount; j++)
        if (loans[j].bookId == id) {
            printf("Cannot delete: copies are currently issued.\n"); return;
        }
    if (hasReservation(-1, id)) {
        printf("Cannot delete: book has reservations.\n"); return;
    }
    for (j = i; j < bookCount - 1; j++) books[j] = books[j + 1];
    bookCount--;
    saveBooks();
    printf("Book deleted successfully.\n");
}

/* ---------- Reservations ---------- */

static int enqueueReservation(int studentId, int bookId) {
    Reservation *p = (Reservation *)malloc(sizeof(Reservation));
    if (!p) return 0;
    p->studentId = studentId;
    p->bookId = bookId;
    p->next = NULL;
    if (!resRear) resFront = resRear = p;
    else { resRear->next = p; resRear = p; }
    return 1;
}

static void reserveBook(void) {
    int sid = readInt("Student ID: ");
    int bid = readInt("Book ID: ");
    int i = findBookIndex(bid);
    if (!findStudent(sid)) { printf("Register the student first.\n"); return; }
    if (i < 0) { printf("Book not found.\n"); return; }
    if (hasLoan(sid, bid)) { printf("Student already has this book issued.\n"); return; }
    if (hasReservation(sid, bid)) { printf("Student already has a reservation.\n"); return; }
    if (books[i].available > 0) {
        printf("A copy is available. Please use Issue Book instead.\n");
        return;
    }
    if (enqueueReservation(sid, bid)) {
        saveReservations();
        printf("Reservation added to the waiting list.\n");
    } else printf("Could not create reservation.\n");
}

static void displayReservations(void) {
    Reservation *p = resFront;
    int position = 1;
    if (!p) { printf("Waiting list is empty.\n"); return; }
    printf("\n--- RESERVATION WAITING LIST (FIFO) ---\n");
    while (p) {
        printf("%d. Student ID: %d | Book ID: %d\n",
               position++, p->studentId, p->bookId);
        p = p->next;
    }
}

static void cancelReservation(void) {
    int sid = readInt("Student ID: ");
    int bid = readInt("Book ID: ");
    Reservation *p = resFront, *prev = NULL;
    while (p && !(p->studentId == sid && p->bookId == bid)) {
        prev = p; p = p->next;
    }
    if (!p) { printf("Reservation not found.\n"); return; }
    if (prev) prev->next = p->next;
    else resFront = p->next;
    if (resRear == p) resRear = prev;
    free(p);
    saveReservations();
    printf("Reservation cancelled.\n");
}

/* ---------- Loans: issue and return ---------- */

static int addLoan(int sid, int bid) {
    int i = findBookIndex(bid);
    if (!findStudent(sid) || i < 0 || books[i].available <= 0 ||
        hasLoan(sid, bid) || loanCount >= MAX_LOANS) return 0;
    loans[loanCount].studentId = sid;
    loans[loanCount].bookId = bid;
    loanCount++;
    books[i].available--;
    return 1;
}

static void issueBook(void) {
    int sid = readInt("Student ID: ");
    int bid = readInt("Book ID: ");
    int i = findBookIndex(bid);
    if (!findStudent(sid)) { printf("Student is not registered.\n"); return; }
    if (i < 0) { printf("Book not found.\n"); return; }
    if (hasLoan(sid, bid)) { printf("This student already borrowed this book.\n"); return; }
    if (books[i].available <= 0) {
        printf("No copies available. Please make a reservation.\n"); return;
    }
    if (hasReservation(sid, bid)) {
        printf("You are already in the waiting list. Cancel reservation before direct issue.\n");
        return;
    }
    if (addLoan(sid, bid)) {
        saveLoans(); saveBooks();
        printf("Book issued successfully.\n");
    } else printf("Could not issue book.\n");
}

static void returnBook(void) {
    int sid = readInt("Student ID: ");
    int bid = readInt("Book ID: ");
    int i = findBookIndex(bid), j, found = -1;

    if (i < 0) { printf("Book not found.\n"); return; }
    for (j = 0; j < loanCount; j++)
        if (loans[j].studentId == sid && loans[j].bookId == bid) {
            found = j; break;
        }
    if (found < 0) { printf("No matching issued-book record found.\n"); return; }

    for (j = found; j < loanCount - 1; j++) loans[j] = loans[j + 1];
    loanCount--;
    books[i].available++;

    /* Give the returned copy to the earliest eligible reservation for this book. */
    {
        Reservation *p = resFront, *prev = NULL;
        while (p) {
            if (p->bookId == bid) {
                if (findStudent(p->studentId) &&
                    !hasLoan(p->studentId, bid)) {
                    int waitingStudent = p->studentId;
                    if (prev) prev->next = p->next;
                    else resFront = p->next;
                    if (resRear == p) resRear = prev;
                    free(p);
                    addLoan(waitingStudent, bid);
                    printf("Book returned. Copy automatically issued to waiting student ID %d.\n",
                           waitingStudent);
                    break;
                } else {
                    Reservation *bad = p;
                    if (prev) prev->next = p->next;
                    else resFront = p->next;
                    if (resRear == bad) resRear = prev;
                    p = p->next;
                    free(bad);
                    continue;
                }
            }
            prev = p;
            p = p->next;
        }
    }

    saveLoans(); saveBooks(); saveReservations();
    printf("Return processed successfully.\n");
}

/* ---------- Complaints: stable priority queue ---------- */

static const char *priorityName(int p) {
    switch (p) {
        case 1: return "CRITICAL";
        case 2: return "HIGH";
        case 3: return "MEDIUM";
        default: return "LOW";
    }
}

static int complaintIdExists(int id) {
    Complaint *p = complaintHead;
    while (p) { if (p->id == id) return 1; p = p->next; }
    return 0;
}

static void addComplaint(void) {
    Complaint *c;
    int id, sid, priority;
    char category[NAME_LEN], description[TEXT_LEN];

    id = readInt("Complaint ID: ");
    sid = readInt("Student ID: ");
    if (id <= 0 || complaintIdExists(id)) {
        printf("Invalid or duplicate complaint ID.\n"); return;
    }
    if (!findStudent(sid)) { printf("Student is not registered.\n"); return; }

    readLine("Category (classroom/lab/water/library/etc.): ",
             category, sizeof(category));
    readLine("Description: ", description, sizeof(description));
    printf("Priority: 1.Critical  2.High  3.Medium  4.Low\n");
    priority = readInt("Choose priority: ");

    if (!validText(category) || !validText(description) ||
        priority < 1 || priority > 4) {
        printf("Invalid complaint details.\n"); return;
    }

    c = (Complaint *)malloc(sizeof(Complaint));
    if (!c) { printf("Memory allocation failed.\n"); return; }

    c->id = id;
    c->studentId = sid;
    snprintf(c->category, sizeof(c->category), "%s", category);
    snprintf(c->description, sizeof(c->description), "%s", description);
    c->priority = priority;
    strcpy(c->status, "Pending");
    c->next = NULL;

    /* Insert after existing complaints of equal priority: FIFO for ties. */
    if (!complaintHead || priority < complaintHead->priority) {
        c->next = complaintHead;
        complaintHead = c;
    } else {
        Complaint *p = complaintHead;
        while (p->next && p->next->priority <= priority) p = p->next;
        c->next = p->next;
        p->next = c;
    }

    saveComplaints();
    printf("Complaint registered successfully.\n");
}

static void displayComplaints(void) {
    Complaint *p = complaintHead;
    if (!p) { printf("No complaints found.\n"); return; }
    printf("\n--- COMPLAINTS (PRIORITY ORDER) ---\n");
    while (p) {
        printf("\nComplaint ID: %d\nStudent ID: %d\nCategory: %s\n"
               "Description: %s\nPriority: %s\nStatus: %s\n",
               p->id, p->studentId, p->category, p->description,
               priorityName(p->priority), p->status);
        p = p->next;
    }
}

static void processNextComplaint(void) {
    Complaint *p = complaintHead;
    while (p && strcmp(p->status, "Pending") != 0) p = p->next;
    if (!p) { printf("No pending complaints.\n"); return; }
    strcpy(p->status, "In Progress");
    saveComplaints();
    printf("Complaint %d assig
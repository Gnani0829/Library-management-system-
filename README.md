#include <iostream>
#include <fstream>
#include <cstring>

using namespace std;

class Book {
private:
    int bookID;
    char title[50];
    char author[50];
    bool issued;

public:
    void addBook() {
        cout << "Enter Book ID: ";
        cin >> bookID;

        cin.ignore();

        cout << "Enter Book Title: ";
        cin.getline(title, 50);

        cout << "Enter Author Name: ";
        cin.getline(author, 50);

        issued = false;
    }

    void displayBook() const {
        cout << "\nBook ID      : " << bookID;
        cout << "\nTitle        : " << title;
        cout << "\nAuthor       : " << author;
        cout << "\nStatus       : ";

        if (issued)
            cout << "Issued";
        else
            cout << "Available";

        cout << endl;
    }

    int getBookID() const {
        return bookID;
    }

    const char* getTitle() const {
        return title;
    }

    const char* getAuthor() const {
        return author;
    }

    bool isIssued() const {
        return issued;
    }

    void issueBook() {
        issued = true;
    }

    void returnBook() {
        issued = false;
    }
};

// Add Book
void addNewBook() {
    Book b;

    ofstream file("library.dat", ios::binary | ios::app);

    b.addBook();

    file.write(reinterpret_cast<char*>(&b), sizeof(b));

    file.close();

    cout << "\nBook Added Successfully!\n";
}

// Display All Books
void displayAllBooks() {
    Book b;

    ifstream file("library.dat", ios::binary);

    cout << "\n===== BOOK LIST =====\n";

    while (file.read(reinterpret_cast<char*>(&b), sizeof(b))) {
        b.displayBook();
    }

    file.close();
}

// Search by Title
void searchByTitle() {
    Book b;
    char searchTitle[50];
    bool found = false;

    cin.ignore();

    cout << "Enter Title to Search: ";
    cin.getline(searchTitle, 50);

    ifstream file("library.dat", ios::binary);

    while (file.read(reinterpret_cast<char*>(&b), sizeof(b))) {

        if (strcmp(b.getTitle(), searchTitle) == 0) {
            b.displayBook();
            found = true;
        }
    }

    file.close();

    if (!found)
        cout << "\nBook Not Found!\n";
}

// Search by Author
void searchByAuthor() {
    Book b;
    char searchAuthor[50];
    bool found = false;

    cin.ignore();

    cout << "Enter Author Name to Search: ";
    cin.getline(searchAuthor, 50);

    ifstream file("library.dat", ios::binary);

    while (file.read(reinterpret_cast<char*>(&b), sizeof(b))) {

        if (strcmp(b.getAuthor(), searchAuthor) == 0) {
            b.displayBook();
            found = true;
        }
    }

    file.close();

    if (!found)
        cout << "\nNo Books Found!\n";
}

// Issue Book
void issueBook() {
    Book b;
    int id;
    bool found = false;

    cout << "Enter Book ID to Issue: ";
    cin >> id;

    fstream file("library.dat", ios::binary | ios::in | ios::out);

    while (file.read(reinterpret_cast<char*>(&b), sizeof(b))) {

        if (b.getBookID() == id) {

            if (b.isIssued()) {
                cout << "\nBook Already Issued!\n";
                file.close();
                return;
            }

            b.issueBook();

            int pos = file.tellg();
            file.seekp(pos - sizeof(b));

            file.write(reinterpret_cast<char*>(&b), sizeof(b));

            cout << "\nBook Issued Successfully!\n";

            found = true;
            break;
        }
    }

    file.close();

    if (!found)
        cout << "\nBook Not Found!\n";
}

// Return Book
void returnBook() {
    Book b;
    int id;
    bool found = false;

    cout << "Enter Book ID to Return: ";
    cin >> id;

    fstream file("library.dat", ios::binary | ios::in | ios::out);

    while (file.read(reinterpret_cast<char*>(&b), sizeof(b))) {

        if (b.getBookID() == id) {

            if (!b.isIssued()) {
                cout << "\nBook is Already Available!\n";
                file.close();
                return;
            }

            b.returnBook();

            int pos = file.tellg();
            file.seekp(pos - sizeof(b));

            file.write(reinterpret_cast<char*>(&b), sizeof(b));

            cout << "\nBook Returned Successfully!\n";

            found = true;
            break;
        }
    }

    file.close();

    if (!found)
        cout << "\nBook Not Found!\n";
}

// Main Function
int main() {

    int choice;

    do {
        cout << "\n========== LIBRARY MANAGEMENT SYSTEM ==========\n";
        cout << "1. Add New Book\n";
        cout << "2. Display All Books\n";
        cout << "3. Search Book by Title\n";
        cout << "4. Search Book by Author\n";
        cout << "5. Issue Book\n";
        cout << "6. Return Book\n";
        cout << "7. Exit\n";

        cout << "Enter Your Choice: ";
        cin >> choice;

        switch (choice) {

        case 1:
            addNewBook();
            break;

        case 2:
            displayAllBooks();
            break;

        case 3:
            searchByTitle();
            break;

        case 4:
            searchByAuthor();
            break;

        case 5:
            issueBook();
            break;

        case 6:
            returnBook();
            break;

        case 7:
            cout << "\nThank You for Using Library Management System.\n";
            break;

        default:
            cout << "\nInvalid Choice!\n";
        }

    } while (choice != 7);

    return 0;
}

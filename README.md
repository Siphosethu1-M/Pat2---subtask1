# Morse Code Research

## What is Morse Code?

Morse Code is a method of communication that uses dots (.) and dashes (-) to represent letters, numbers, and punctuation marks. It allows messages to be transmitted over long distances.

## History of Morse Code

Morse Code was developed by Samuel Morse and Alfred Vail during the 1830s and 1840s. It was designed for use with the electrical telegraph and became one of the first methods of long-distance communication.

## How Morse Code Works

Each letter and number is represented by a unique combination of dots and dashes.

Examples:

A = .-

B = -...

C = -.-.

D = -..

E = .

The word "HELLO" in Morse Code is:

.... . .-.. .-.. ---

## References

- https://en.wikipedia.org/wiki/Morse_code
- https://www.britannica.com/topic/Morse-Code

- #include <iostream>
#include <string>
using namespace std;

string morseCode(char c)
{
    switch(toupper(c))
    {
        case 'A': return ".-";
        case 'B': return "-...";
        case 'C': return "-.-.";
        case 'D': return "-..";
        case 'E': return ".";
        case 'F': return "..-.";
        case 'G': return "--.";
        case 'H': return "....";
        case 'I': return "..";
        case 'J': return ".---";
        case 'K': return "-.-";
        case 'L': return ".-..";
        case 'M': return "--";
        case 'N': return "-.";
        case 'O': return "---";
        case 'P': return ".--.";
        case 'Q': return "--.-";
        case 'R': return ".-.";
        case 'S': return "...";
        case 'T': return "-";
        case 'U': return "..-";
        case 'V': return "...-";
        case 'W': return ".--";
        case 'X': return "-..-";
        case 'Y': return "-.--";
        case 'Z': return "--..";
        case ' ': return "/";
        default: return "";
    }
}

int main()
{
    string message;
    string translation = "";

    cout << "Enter a message: ";
    getline(cin, message);

    cout << "\nLetter\tMorse Code\n";

    for(char c : message)
    {
        string code = morseCode(c);

        if(code != "")
        {
            cout << c << "\t" << code << endl;
            translation += code + " ";
        }
    }

    cout << "\nFull Morse Code Translation:\n";
    cout << translation << endl;

    return 0;
}

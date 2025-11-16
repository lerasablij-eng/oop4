#include <iostream>
#include <cmath>
#include <windows.h>
using namespace std;

class Triangle {
private:
    double a, b, c; 

public:
    
    Triangle() : a(0), b(0), c(0) {}
    Triangle(double a, double b, double c) : a(a), b(b), c(c) {}

    void встановитиA(double x) { a = x; }
    void встановитиB(double x) { b = x; }
    void встановитиC(double x) { c = x; }

    double отриматиA() const { return a; }
    double отриматиB() const { return b; }
    double отриматиC() const { return c; }

   
    double периметр() const {
        return a + b + c;
    }

    
    double площа() const {
        double p = периметр() / 2;
        return sqrt(p * (p - a) * (p - b) * (p - c));
    }

    
    double висотаA() const { return 2 * площа() / a; }
    double висотаB() const { return 2 * площа() / b; }
    double висотаC() const { return 2 * площа() / c; }

    
    string тип() const {
        if (fabs(a - b) < 1e-6 && fabs(b - c) < 1e-6)
            return "Рівносторонній";
        else if (fabs(a - b) < 1e-6 || fabs(a - c) < 1e-6 || fabs(b - c) < 1e-6)
            return "Рівнобедрений";
        else if (fabs(a * a + b * b - c * c) < 1e-6 ||
            fabs(a * a + c * c - b * b) < 1e-6 ||
            fabs(b * b + c * c - a * a) < 1e-6)
            return "Прямокутний";
        return "Звичайний";
    }

    
    Triangle operator+(double value) const {
        return Triangle(a + value, b + value, c + value);
    }

    
    bool operator==(const Triangle& t) const {
        return fabs(a - t.a) < 1e-6 &&
            fabs(b - t.b) < 1e-6 &&
            fabs(c - t.c) < 1e-6;
    }

    
    bool operator<(const Triangle& t) const {
        return площа() < t.площа();
    }

    friend ostream& operator<<(ostream& out, const Triangle& t) {
        out << "Трикутник(" << t.a << ", " << t.b << ", " << t.c << ")";
        return out;
    }
};


int main() {
    
    SetConsoleCP(1251);
    SetConsoleOutputCP(1251);

    Triangle t1(3, 4, 5);
    Triangle t2 = t1 + 2;

    cout << "Перший трикутник: " << t1 << endl;
    cout << "Периметр: " << t1.периметр() << endl;
    cout << "Площа: " << t1.площа() << endl;
    cout << "Тип: " << t1.тип() << endl;

    cout << "\nДругий трикутник (збільшений на 2): " << t2 << endl;

    if (t1 < t2)
        cout << "\nПерший трикутник має меншу площу, ніж другий\n";
    else
        cout << "\nПерший трикутник має більшу або рівну площу, ніж другий\n";

    return 0;
}

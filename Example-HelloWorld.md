The skeleton of a correct input file contains a sequence of statements followed by the keyword ’where’ after which there exist the parameters.

```
C = A + B 

where

A: matrix(3, 2) 
B: matrix(3, 2)
```

Different statements in I❤️LA should be separated by a line or a semicolon, so are the parameters. When compiling the source code, I❤️LA will use the file name as the name of the output function. For some languages like Python with Numpy, we even create a helper function that generates corresponding random data as the parameters, thus we can call the output function with those parameters in main function. It will teach the user how to use the function.

The output Eigen code is as follows.
```
#include <Eigen/Core>
#include <Eigen/Dense>
#include <Eigen/Sparse>
#include <iostream>
#include <set>

/**
 * myExpression
 *
 * @param A  matrix(3, 2)
 * @param B  matrix(3, 2)
 * @return C
 */
Eigen::Matrix<double, 3, 2> myExpression(
    const Eigen::Matrix<double, 3, 2> & A,
    const Eigen::Matrix<double, 3, 2> & B)
{
    Eigen::Matrix<double, 3, 2> C = A + B;

    return C;
}


void generateRandomData(Eigen::Matrix<double, 3, 2> & A,
    Eigen::Matrix<double, 3, 2> & B)
{
    A = Eigen::MatrixXd::Random(3, 2);
    B = Eigen::MatrixXd::Random(3, 2);
}


int main(int argc, char *argv[])
{
    Eigen::Matrix<double, 3, 2> A;
    Eigen::Matrix<double, 3, 2> B;
    generateRandomData(A, B);
    Eigen::Matrix<double, 3, 2> func_value = myExpression(A, B);
    std::cout<<"func_value:\n"<<func_value<<std::endl;
    return 0;
}
```


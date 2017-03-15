## background
the Matlab solver for matrix division is based on LAPACK numerical routines, but in the case where the matrix is tridiagonal (i.e. has only the leading and two adjacent diagonals non-zero) there is an easy way of computing the left product. It's based on substitution, and is not complex code. It's found to be a little faster than the LAPACK routines for our matrices.

## summary of inputs and output
    % Function to solve b = a*x by Gaussian elimination where
    % the matrix a is a packed tridiagonal matrix
    % Inputs
    %   a    Packed tridiagonal matrix, N by N unpacked
    %   b    Column vector of length N
    % Output 
    %   x    Solution of b = a*x; Column vector of length N



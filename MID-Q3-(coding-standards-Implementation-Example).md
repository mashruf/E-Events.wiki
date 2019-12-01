<pre>
# created on 28 November,2019
# @author:mashruf


# Method to find
# whether the number
# prime or not
def prime_number_checking(number):

    # Prime number is always greater than 1
    if number > 1:
        for i in range(2, number):
            if (number % i) == 0:
                print(number, "is a prime number:")
                return False
                break
        else:
            print(number, "is a prime number:")
            return True

    # if the entered number is less than or equal to 1
    # then it is not prime number
    else:
        print(number, "is a prime number:")
        return False


# Method to find maximum
# in array[] of size arr_length
def maximum_value(array, arr_length):
    # Initialize maximum element
    maximum = array[0]

    # Traverse array elements from second
    # and compare every element with
    # current max
    for i in range(1, arr_length):
        if array[i] > maximum:
            maximum = array[i]

    return maximum


# Driver code for Prime Number
num = int(input("Enter any number: "))
print(prime_number_checking(num))


# Driver Code for Maximum Number
arr = [10, 324, 45, 90, 9808]
length_arr = len(arr)
Ans = maximum_value(arr, length_arr)
print("Largest in given array is", Ans)
</pre>
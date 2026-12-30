def common_elements(arr1, arr2):
    result = []

    for num in arr1:
        if num in arr2 and num not in result:
            result.append(num)

    return result


arr1 = [1, 2, 2, 3, 4]
arr2 = [2, 2, 4, 5]

print(common_elements(arr1, arr2))

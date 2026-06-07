# Intersection-of-Two-Arrays
nums1 = list(map(int,input("Enter first array: ").split()))
nums2 = list(map(int,input("Enter second array: ").split()))
a = list(set(nums1))
b = list(set(nums2))
n = len(a)
m = len(b)
r = []
for i in range(n):
    for j in range(m):
        if a[i] == b[j]:
            r.append(a[i])
print("Intersection array:", r)

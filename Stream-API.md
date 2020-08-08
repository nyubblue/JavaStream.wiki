1. using `.collect()` to create a List, Set or Map from streams
sample: `List<Integer> intList = intStream.collect(Collectors.toList());`                                                                                     
        `Map<Integer,Integer> intMap = intStream.collect(Collectors.toMap(i -> i, i -> i+10));'
*Note: You can use to toArray() function to create a array by stream , following:
`Integer[] intArray = intStream.toArray(Integer[]::new);`


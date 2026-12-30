Cortex XQL Command Reference | page | Cortex XQL (Extended Query Language) is a powerful query language used in the Cortex platform for threat hunting, investigation, and analytics across your security data. | docs/xql/readme.md
Reference overview | page | Cortex XQL (Cortex Query Language) is the query language for threat hunting, investigation, and analytics across security data in Cortex. | docs/xql/readme/introduction.md
Browse the reference | page | Use this page for quick access to the main XQL reference sections. | docs/xql/readme/summary.md
Functions | page | XQL functions run inside stages and return a value. | docs/xql/readme/functions.md
Functions overview | page | XQL functions run inside stages to transform, compare, and aggregate data. | docs/xql/readme/functions/index.md
Functions list | page | The following table lists all available XQL functions: | Function | Description | | --- | --- | | [`acos`](acos.md) | Calculate the inverse cosine (arccosine) of a numerical expression | | [`acosh`](acosh.md) | Calculate the inverse hyperbo | docs/xql/readme/functions/functions-list.md
acos | function | Use the `acos()` function to calculate the principal value of the inverse cosine (arccosine) of a numerical expression. | docs/xql/readme/functions/acos.md
acosh | function | Use the `acosh()` function to calculate the inverse hyperbolic cosine of a numeric value. | docs/xql/readme/functions/acosh.md
add | function | Use the `add()` function to calculate the sum of two numbers. | docs/xql/readme/functions/add.md
approx_count | function | Use the `approx_count()` function to calculate an approximate count of distinct values in a specified field. | docs/xql/readme/functions/approx_count.md
approx_quantiles | function | Use the `approx_quantiles()` function to calculate and return approximate boundaries for a specified field, producing an array of values that define the quantiles. | docs/xql/readme/functions/approx_quantiles.md
approx_top | function | Use the `approx_top()` function to return the most frequently occurring elements or highest-sum elements for a specified field. | docs/xql/readme/functions/approx_top.md
array_all | function | Use the `array_all()` function to determine if all elements within a specified array satisfy a defined boolean condition. | docs/xql/readme/functions/array_all.md
array_any | function | Use the `array_any()` function to determine if at least one element within a specified array satisfies a defined boolean condition. | docs/xql/readme/functions/array_any.md
array_length | function | Use the `array_length()` function to return the number of elements in an array. | docs/xql/readme/functions/array_length.md
arrayconcat | function | Use the `arrayconcat()` function to combine the elements of two or more specified arrays into a single, new array. | docs/xql/readme/functions/arrayconcat.md
arraycreate | function | Use the `arraycreate()` function to return a new array based on the given parameters defined for its elements. | docs/xql/readme/functions/arraycreate.md
arraydistinct | function | Use the `arraydistinct()` function to return a new array containing only the unique values found in the original input array. | docs/xql/readme/functions/arraydistinct.md
arrayfilter | function | Use the `arrayfilter()` function to create a new array containing only the elements from the original input array that satisfy a specified boolean condition. | docs/xql/readme/functions/arrayfilter.md
arrayindex | function | Use the `arrayindex()` function to retrieve a single element from a specified array by its numerical position, or index. | docs/xql/readme/functions/arrayindex.md
arrayindexof | function | Use the `arrayindexof()` function to return the index of the first occurrence of a specified element in an array that satisfies a condition, or 0 if a general boolean condition matches. | docs/xql/readme/functions/arrayindexof.md
arraymap | function | Use the `arraymap()` function to apply a specified callable function to every element of an input array, returning a new array containing the transformed elements. | docs/xql/readme/functions/arraymap.md
arraymerge | function | Use the `arraymerge()` function to flatten an input array containing JSON strings representing arrays into a single, merged XQL array. | docs/xql/readme/functions/arraymerge.md
arrayrange | function | Use the `arrayrange()` function to return a new array containing a subset of elements from an original array. | docs/xql/readme/functions/arrayrange.md
arraystring | function | Use the `arraystring()` function to convert an array into a single string by joining its elements with a specified delimiter. | docs/xql/readme/functions/arraystring.md
asin | function | Use the `asin()` function to calculate the principal value of the inverse sine (arcsine) of a numerical expression. | docs/xql/readme/functions/asin.md
asinh | function | Use the `asinh()` function to calculate the inverse hyperbolic sine of a numeric value. | docs/xql/readme/functions/asinh.md
atan | function | Use the `atan()` function to calculate the principal value of the inverse tangent (arctangent) of a numerical expression. | docs/xql/readme/functions/atan.md
atan2 | function | Use the `atan2()` function to calculate the angle in radians between the positive x-axis and the ray from the origin to the point (x, y), using the signs of both arguments to determine the quadrant of the result. | docs/xql/readme/functions/atan2.md
atanh | function | Use the `atanh()` function to calculate the inverse hyperbolic tangent of a numeric value. | docs/xql/readme/functions/atanh.md
avg (comp) | function | Use the avg() function to calculate the average value of a numerical field within a group of rows. | docs/xql/readme/functions/avg_with_comp_stage.md
avg (windowcomp) | function | Use the avg() function within the `windowcomp` stage to calculate and return a single average value of a specified numerical field over a defined "window" or group of rows. | docs/xql/readme/functions/avg_with_windowcomp_stage.md
bitwise_and | function | Use the `bitwise_and()` function to perform a bitwise AND operation between two integer values. | docs/xql/readme/functions/bitwise_and.md
bitwise_or | function | Use the `bitwise_or()` function to perform a bitwise OR operation between two integer values. | docs/xql/readme/functions/bitwise_or.md
bitwise_sleft | function | Use the `bitwise_sleft()` function to perform a bitwise left shift operation on an integer value by a specified number of positions. | docs/xql/readme/functions/bitwise_sleft.md
bitwise_sright | function | Use the `bitwise_sright()` function to perform a bitwise right shift operation on an integer value by a specified number of positions. | docs/xql/readme/functions/bitwise_sright.md
bitwise_xor | function | Use the `bitwise_xor()` function to perform a bitwise exclusive OR (XOR) operation between two integer values. | docs/xql/readme/functions/bitwise_xor.md
cbrt | function | Use the `cbrt()` function to calculate the cube root of a numeric value. | docs/xql/readme/functions/cbrt.md
ceil | function | Use the `ceil()` function to convert a field containing a number and return an integer rounded up to the nearest whole number. | docs/xql/readme/functions/ceil.md
coalesce | function | Use the `coalesce()` function to return the first non-NULL value from a defined list of input fields or expressions. | docs/xql/readme/functions/coalesce.md
concat | function | Use the `concat()` function to join two or more strings into a single, cohesive string. | docs/xql/readme/functions/concat.md
convert_from_base_64 | function | Use the `convert_from_base_64()` function to decode a base64-encoded input string and return it in its original, decoded string format. | docs/xql/readme/functions/convert_from_base_64.md
convert_to_base_64 | function | Use the `convert_to_base_64()` function to encode an input string into its base64 representation. | docs/xql/readme/functions/convert_to_base_64.md
cos | function | Use the `cos()` function to calculate the cosine of a numeric value specified in radians. | docs/xql/readme/functions/cos.md
cosh | function | Use the `cosh()` function to calculate the hyperbolic cosine of a numeric value. | docs/xql/readme/functions/cosh.md
cosine_distance | function | Use the `cosine_distance()` function to calculate the cosine distance between two numeric vectors (arrays). | docs/xql/readme/functions/cosine_distance.md
cot | function | Use the `cot()` function to calculate the cotangent of a numeric value specified in radians. | docs/xql/readme/functions/cot.md
coth | function | Use the `coth()` function to calculate the hyperbolic cotangent of a numeric value. | docs/xql/readme/functions/coth.md
count (comp) | function | Use the count() function within a comp stage to calculate and return the number of non-null values found for a specified field, or the total number of rows if no field is specified, over a group of rows. | docs/xql/readme/functions/count_with_comp_stage.md
count (windowcomp) | function | Use the count() function within a windowcomp stage to calculate and return a single count value over a defined window or group of rows, presenting the result for each row within that window frame. | docs/xql/readme/functions/count_with_windowcomp_stage.md
count_distinct | function | Use the count_distinct() function within a comp stage to calculate and return a single count representing the number of unique values found for a specified field over a group of rows. | docs/xql/readme/functions/count_distinct.md
csc | function | Use the `csc()` function to calculate the cosecant of a numeric value specified in radians. | docs/xql/readme/functions/csc.md
csch | function | Use the `csch()` function to calculate the hyperbolic cosecant of a numeric value. | docs/xql/readme/functions/csch.md
current_time | function | Use the `current_time()` function to return a `TIMESTAMP` value representing the exact time at which the query is executed. | docs/xql/readme/functions/current_time.md
date_floor | function | Use the `date_floor()` function to return a new timestamp that is rounded down to the nearest whole value of a specified time unit. | docs/xql/readme/functions/date_floor.md
div | function | Use the `div()` function to perform integer division of two numeric values, returning the quotient without the remainder. | docs/xql/readme/functions/div.md
divide | function | Use the `divide()` function to perform arithmetic division, calculating the quotient of two numbers. | docs/xql/readme/functions/divide.md
earliest | function | Use the earliest() function to retrieve the chronologically oldest value of a specified field within a grouped set of records. | docs/xql/readme/functions/earliest.md
euclidean_distance | function | Use the `euclidean_distance()` function to calculate the Euclidean distance between two numeric vectors (arrays). | docs/xql/readme/functions/euclidean_distance.md
exp | function | Use the `exp()` function to calculate the value of Euler's number `e` raised to the power of a numeric value. | docs/xql/readme/functions/exp.md
extract_time | function | Use the `extract_time()` function to isolate and return specific components of a timestamp, such as the year, month, or hour. | docs/xql/readme/functions/extract_time.md
extract_url_host | function | Use the `extract_url_host()` function to return the host portion of a given URL string. | docs/xql/readme/functions/extract_url_host.md
extract_url_pub_suffix | function | Use the `extract_url_pub_suffix()` function to return the public suffix of a given URL string (for example, "com", "org", "net"). | docs/xql/readme/functions/extract_url_pub_suffix.md
extract_url_registered_domain | function | Use the `extract_url_registered_domain()` function to retrieve the registered domain (also known as the registerable domain) from a URL string. | docs/xql/readme/functions/extract_url_registered_domain.md
first | function | Use the first() function to retrieve the first chronologically recorded value of a specified field within a grouped set of records. | docs/xql/readme/functions/first.md
first_value | function | Use the first_value() function to retrieve the first value of a specified field within an ordered partition of records, typically used for baseline comparisons across a sequence of events. | docs/xql/readme/functions/first_value.md
floor | function | Use the `floor()` function to convert a field containing a number and return an integer rounded down to the nearest whole number. | docs/xql/readme/functions/floor.md
format_string | function | Use the `format_string()` function to construct dynamic strings by inserting values into a predefined format. | docs/xql/readme/functions/format_string.md
format_timestamp | function | Use the `format_timestamp()` function to return a string by formatting a given timestamp according to a specified string format. | docs/xql/readme/functions/format_timestamp.md
greatest | function | Use the `greatest()` function to return the largest value from a list of expressions. | docs/xql/readme/functions/greatest.md
hierarchy_match | function | Use the `hierarchy_match()` function to determine whether an asset belongs to a specified node in the organizational (org) asset hierarchy. | docs/xql/readme/functions/hierarchy_match.md
if | function | Use the `if()` function to evaluate a boolean condition and return a specific value based on whether the result is true or false. | docs/xql/readme/functions/if.md
incidr | function | Use the `incidr()` function to determine if an IPv4 address is contained within one or more specified Classless Inter-Domain Routing (CIDR) blocks. | docs/xql/readme/functions/incidr.md
incidr6 | function | Use the `incidr6()` function to determine if an IPv6 address falls within one or more specified Classless Inter-Domain Routing (CIDR) blocks. | docs/xql/readme/functions/incidr6.md
incidrlist | function | Use the `incidrlist()` function to check if **all** IP addresses provided in a comma-separated list are contained within a given IPv4 CIDR range. | docs/xql/readme/functions/incidrlist.md
int_to_ip | function | Use the `int_to_ip()` function to convert a signed integer representation of an IPv4 address into its standard dotted-decimal string equivalent. | docs/xql/readme/functions/int_to_ip.md
ip_to_int | function | Use the `ip_to_int()` function to safely convert a string representation of an IPv4 address into its signed integer equivalent. | docs/xql/readme/functions/ip_to_int.md
is_ipv4 | function | Use the `is_ipv4()` function to determine if a string value represents a valid IPv4 address. | docs/xql/readme/functions/is_ipv4.md
is_ipv6 | function | Use the `is_ipv6()` function to determine if a string value represents a valid IPv6 address. | docs/xql/readme/functions/is_ipv6.md
is_known_private_ipv4 | function | Use the `is_known_private_ipv4()` function to determine if a string value represents a known private, non-routable IPv4 address. | docs/xql/readme/functions/is_known_private_ipv4.md
is_known_private_ipv6 | function | Use the `is_known_private_ipv6()` function to determine if a string value represents a known private, non-routable IPv6 address. | docs/xql/readme/functions/is_known_private_ipv6.md
is_sla_breached | function | Use the `is_sla_breached()` function to return a boolean value indicating whether an SLA has breached its goal. | docs/xql/readme/functions/is_sla_breached.md
json_extract | function | Use the `json_extract()` function to extract a specific JSON object or array from within a larger JSON-formatted string by navigating a specified path. | docs/xql/readme/functions/json_extract.md
json_extract_array | function | Use the `json_extract_array()` function to accept a string that represents a JSON array and returns an XQL-native array. | docs/xql/readme/functions/json_extract_array.md
json_extract_scalar | function | Use the `json_extract_scalar()` function to retrieve a single, atomic value—such as a string, number, or boolean—from a JSON object. | docs/xql/readme/functions/json_extract_scalar.md
json_extract_scalar_array | function | Use the `json_extract_scalar_array()` function to extract a JSON array containing scalar values (strings, numbers, booleans) from a JSON object and represent it as an XQL array of strings. | docs/xql/readme/functions/json_extract_scalar_array.md
json_path_extract | function | Use the `json_path_extract()` function to retrieve values from a JSON string based on a specified JSONPath expression. | docs/xql/readme/functions/json_path_extract.md
XQL JSON Functions Reference | function | *** ## Parts - [Part 2](xql-json-functions-reference--02-core-concept-when-the-four-standard-extraction-functions-are.md) - [Part 3](xql-json-functions-reference--03-comparison.md) | docs/xql/readme/functions/xql-json-functions-reference.md
lag | function | Use the lag() function to access data from a preceding row in the same result set, enabling comparisons between the current row and a previous one. | docs/xql/readme/functions/lag.md
last | function | Use the last() function to retrieve the last chronologically recorded value of a specified field within a grouped set of records. | docs/xql/readme/functions/last.md
last_value | function | Use the `last_*value()` function within the `windowcomp` stage to retrieve the value of a specified field from the last row within a defined window or partition. | docs/xql/readme/functions/last_value.md
latest | function | Use the latest() function within a comp or windowcomp stage to retrieve the single chronologically latest value for a specified field within each group of rows. | docs/xql/readme/functions/latest.md
least | function | Use the `least()` function to return the smallest value from a list of expressions. | docs/xql/readme/functions/least.md
len | function | Use the `len()` function to return the number of characters contained in a specified string. | docs/xql/readme/functions/len.md
list (comp) | function | Use the `list()` function to collect all values of a specified field across grouped rows and return them as an array (list) within the `comp` stage. | docs/xql/readme/functions/list_with_comp_stage.md
ln | function | Use the `ln()` function to calculate the natural logarithm (base `e`) of a numeric value. | docs/xql/readme/functions/ln.md
log | function | Use the `log()` function to calculate the logarithm of a numeric value with a specified base. | docs/xql/readme/functions/log.md
log10 | function | Use the `log10()` function to calculate the base-10 (common) logarithm of a numeric value. | docs/xql/readme/functions/log10.md
lowercase | function | Use the `lowercase()` function to convert all characters in a specified string field or literal to their corresponding lowercase representation. | docs/xql/readme/functions/lowercase.md
ltrim | function | Use the `ltrim()` function to remove specified characters or whitespace from the beginning (left side) of a string. | docs/xql/readme/functions/ltrim.md
max (comp) | function | Use the `max()` function to return the maximum value of a specified field across all rows in each group within the `comp` stage. | docs/xql/readme/functions/max_with_comp_stage.md
max (windowcomp) | function | Use the `max()` function within the `windowcomp` stage to compute the maximum value of a specified field over a window of rows. | docs/xql/readme/functions/max_with_windowcomp_stage.md
max_by | function | Use the `max_by()` function to return the value of one expression corresponding to the maximum value of another expression within a group. | docs/xql/readme/functions/max_by.md
md5 | function | Use the `md5()` function to compute the MD5 (Message-Digest Algorithm 5) hash of an input string. | docs/xql/readme/functions/md5.md
median (comp) | function | Use the `median()` function to return the median (middle value) of a specified numeric field across all rows in each group within the `comp` stage. | docs/xql/readme/functions/median_with_comp_stage.md
median (windowcomp) | function | Use the `median()` function within the `windowcomp` stage to compute the median value of a specified numeric field over a window of rows. | docs/xql/readme/functions/median_with_windowcomp_stage.md
min (comp) | function | Use the `min()` function to return the minimum value of a specified field across all rows in each group within the `comp` stage. | docs/xql/readme/functions/min_with_comp_stage.md
min (windowcomp) | function | Use the `min()` function within the `windowcomp` stage to compute the minimum value of a specified field over a window of rows. | docs/xql/readme/functions/min_with_windowcomp_stage.md
min_by | function | Use the `min_by()` function to return the value of one expression corresponding to the minimum value of another expression within a group. | docs/xql/readme/functions/min_by.md
mod | function | Use the `mod()` function to calculate the remainder (modulus) of the division of two numeric values. | docs/xql/readme/functions/mod.md
multiply | function | Use the `multiply()` function to calculate the product of two numbers. | docs/xql/readme/functions/multiply.md
object_create | function | Use the `object_create()` function to construct a new object by defining specific key-value pairs. | docs/xql/readme/functions/object_create.md
object_merge | function | Use the `object_merge()` function to construct a new object by merging the key-value pairs from two or more existing objects. | docs/xql/readme/functions/object_merge.md
parse_epoch | function | Use the `parse_epoch()` function to return a Unix epoch integer value by converting a string representation of a timestamp. | docs/xql/readme/functions/parse_epoch.md
parse_timestamp | function | Use the `parse_timestamp()` function to convert a string representation of a timestamp into a `TIMESTAMP` object. | docs/xql/readme/functions/parse_timestamp.md
pow | function | Use the `pow()` function to calculate the value of a number raised to the power of another number. | docs/xql/readme/functions/pow.md
power | function | Use the `power()` function to calculate the value of a number raised to the power of another number. | docs/xql/readme/functions/power.md
rand | function | Use the `rand()` function to generate a pseudo-random floating-point number between 0 (inclusive) and 1 (exclusive). | docs/xql/readme/functions/rand.md
range_bucket | function | Use the `range_bucket()` function to determine which bucket a numeric value falls into, given an array of bucket boundaries. | docs/xql/readme/functions/range_bucket.md
rank (windowcomp) | function | Use the `rank()` function within the `windowcomp` stage to assign a rank to each row within a partition based on the specified sort order. | docs/xql/readme/functions/rank_with_windowcomp_stage.md
regexcapture | function | Use the `regexcapture()` function to extract from a string substrings that match specified named regular expression groups and return them as a JSON object. | docs/xql/readme/functions/regexcapture.md
regextract | function | Use the `regextract()` function to extract a substring from a field value using a regular expression pattern. | docs/xql/readme/functions/regextract.md
replace | function | Use the `replace()` function to substitute all occurrences of a specified substring within a string field with a new replacement string. | docs/xql/readme/functions/replace.md
replex | function | Use the `replex()` function to identify a substring (pattern) and replace it with a new string. | docs/xql/readme/functions/replex.md
round | function | Use the `round()` function to take a numeric input (either a float or an integer) and return the value rounded to the nearest whole integer. | docs/xql/readme/functions/round.md
row_number (windowcomp) | function | Use the `row_number()` function within the `windowcomp` stage to assign a unique sequential integer to each row within a partition, based on the specified sort order. | docs/xql/readme/functions/row_number_with_windowcomp_stage.md
rtrim | function | Use the `rtrim()` function to remove specific characters or whitespace from the end (right side) of a given string. | docs/xql/readme/functions/rtrim.md
safe_add | function | Use the `safe_add()` function to perform addition of two numeric values with overflow protection. | docs/xql/readme/functions/safe_add.md
safe_divide | function | Use the `safe_divide()` function to perform division of two numeric values with error protection. | docs/xql/readme/functions/safe_divide.md
safe_multiply | function | Use the `safe_multiply()` function to perform multiplication of two numeric values with overflow protection. | docs/xql/readme/functions/safe_multiply.md
safe_negate | function | Use the `safe_negate()` function to negate a numeric value with overflow protection. | docs/xql/readme/functions/safe_negate.md
safe_subtract | function | Use the `safe_subtract()` function to perform subtraction of two numeric values with overflow protection. | docs/xql/readme/functions/safe_subtract.md
sec | function | Use the `sec()` function to calculate the secant of a numeric value specified in radians. | docs/xql/readme/functions/sec.md
sech | function | Use the `sech()` function to calculate the hyperbolic secant of a numeric value. | docs/xql/readme/functions/sech.md
sha1 | function | Use the `sha1()` function to compute the SHA-1 (Secure Hash Algorithm 1) hash of an input string. | docs/xql/readme/functions/sha1.md
sha256 | function | Use the `sha256()` function to compute the SHA-256 (Secure Hash Algorithm 256) hash of an input string, producing a unique 64-character hexadecimal fingerprint. | docs/xql/readme/functions/sha256.md
sha512 | function | Use the `sha512()` function to compute the SHA-512 (Secure Hash Algorithm 512) hash of an input string. | docs/xql/readme/functions/sha512.md
sign | function | Use the `sign()` function to determine the sign of a numeric value. | docs/xql/readme/functions/sign.md
sin | function | Use the `sin()` function to calculate the sine of a numeric value specified in radians. | docs/xql/readme/functions/sin.md
sinh | function | Use the `sinh()` function to calculate the hyperbolic sine of a numeric value. | docs/xql/readme/functions/sinh.md
sla_time_remaining | function | Use the `sla_time_remaining()` function to return the duration left, in seconds, until an SLA breach occurs. | docs/xql/readme/functions/sla_time_remaining.md
split | function | Use the `split()` function to divide a string into an array of substrings based on a specified delimiter. | docs/xql/readme/functions/split.md
sqrt | function | Use the `sqrt()` function to calculate the square root of a numeric value. | docs/xql/readme/functions/sqrt.md
stddev_population (comp) | function | Use the `stddev_population()` function to compute the population standard deviation of a specified numeric field across all rows in each group within the `comp` stage. | docs/xql/readme/functions/stddev_population_with_comp_stage.md
stddev_population (windowcomp) | function | Use the `stddev_population()` function within the `windowcomp` stage to compute the population standard deviation of a specified numeric field over a window of rows. | docs/xql/readme/functions/stddev_population_with_windowcomp_stage.md
stddev_sample (comp) | function | Use the `stddev_sample()` function to compute the sample standard deviation of a specified numeric field across all rows in each group within the `comp` stage. | docs/xql/readme/functions/stddev_sample_with_comp_stage.md
stddev_sample (windowcomp) | function | Use the `stddev_sample()` function within the `windowcomp` stage to compute the sample standard deviation of a specified numeric field over a window of rows. | docs/xql/readme/functions/stddev_sample_with_windowcomp_stage.md
string_count | function | Use the `string_count()` function to count the number of times a specified substring (pattern) appears within a given string. | docs/xql/readme/functions/string_count.md
subtract | function | Use the `subtract()` function to calculate the difference between two numbers by subtracting the second argument from the first. | docs/xql/readme/functions/subtract.md
sum (comp) | function | Use the `sum()` function to compute the sum of all values of a specified numeric field across all rows in each group within the `comp` stage. | docs/xql/readme/functions/sum_with_comp_stage.md
sum (windowcomp) | function | Use the `sum()` function within the `windowcomp` stage to compute the sum of a specified numeric field over a window of rows. | docs/xql/readme/functions/sum_with_windowcomp_stage.md
tan | function | Use the `tan()` function to calculate the tangent of a numeric value specified in radians. | docs/xql/readme/functions/tan.md
tanh | function | Use the `tanh()` function to calculate the hyperbolic tangent of a numeric value. | docs/xql/readme/functions/tanh.md
time_frame_end | function | Use the `time_frame_end()` function to return the timestamp object that represents the end of the time frame configured for the overall XQL query. | docs/xql/readme/functions/time_frame_end.md
timestamp_diff | function | Use the `timestamp_diff()` function to calculate the numerical difference between two timestamps in a specified unit. | docs/xql/readme/functions/timestamp_diff.md
timestamp_seconds | function | Use the `timestamp_seconds()` function to convert an integer value representing Unix epoch time in seconds into a timestamp. | docs/xql/readme/functions/timestamp_seconds.md
to_boolean | function | Use the `to_boolean()` function to explicitly transform string representations of boolean values into their native boolean data type. | docs/xql/readme/functions/to_boolean.md
to_epoch | function | Use the `to_epoch()` function to convert a timestamp value into the Unix epoch timestamp format. | docs/xql/readme/functions/to_epoch.md
to_float | function | Use the `to_float()` function to convert a string value that represents a number or a numeric data type into a floating-point number. | docs/xql/readme/functions/to_float.md
to_integer | function | Use the `to_integer()` function to convert a string representation of a number into an integer value. | docs/xql/readme/functions/to_integer.md
to_json_string | function | Use the `to_json_string()` function to convert values of any data type into a JSON formatted string. | docs/xql/readme/functions/to_json_string.md
to_number | function | Use the `to_number()` function to convert a string value that represents a number or a numeric data type into a floating-point number. | docs/xql/readme/functions/to_number.md
to_string | function | Use the `to_string()` function to convert a non-string value (such as a number, float, or boolean) into its string representation. | docs/xql/readme/functions/to_string.md
to_timestamp | function | Use the `to_timestamp()` function to convert an integer value representing Unix epoch time into a human-readable TIMESTAMP data type. | docs/xql/readme/functions/to_timestamp.md
trim | function | Use the `trim()` function to remove specified characters or whitespace from the beginning and end of a given string. | docs/xql/readme/functions/trim.md
trunc | function | Use the `trunc()` function to truncate a numeric value to a specified number of decimal places by removing (not rounding) the extra digits. | docs/xql/readme/functions/trunc.md
uppercase | function | Use the `uppercase()` function to convert all characters in a given string field value or literal to their uppercase equivalents. | docs/xql/readme/functions/uppercase.md
values | function | Use the `values()` function to collect all distinct (unique) values of a specified field across grouped rows within the `comp` stage and return them as an array. | docs/xql/readme/functions/values.md
var | function | Use the `var()` function to compute the variance of a specified numeric field across all rows in each group within the `comp` stage. | docs/xql/readme/functions/var.md
wildcard_match | function | Use the `wildcard_match` function to determine if a given string matches a specified wildcard pattern. | docs/xql/readme/functions/wildcard_match.md
Stages | page | XQL stages define how data flows through a query pipeline. | docs/xql/readme/stages.md
Stages overview | page | XQL pipeline stages define query structure and control query flow. | docs/xql/readme/stages/index.md
Stages list | page | The following table lists all available XQL pipeline stages: | Stage | Description | | --- | --- | | [`alter`](alter.md) | Manipulate data by changing existing field values or creating new fields | | [`arrayexpand`](arrayexpand.md) | Expand | docs/xql/readme/stages/stages-list.md
alter | stage | Use the `alter` stage to manipulate data by changing existing field values or creating new fields based on constants, other fields, or the results of various XQL functions. | docs/xql/readme/stages/alter.md
arrayexpand | stage | Use the `arrayexpand` stage to expand the values of a multi-value array field into separate events, creating a new record in the result set for each item present in the array.This is particularly useful when you need to analyze or filter in | docs/xql/readme/stages/arrayexpand.md
bin | stage | Use the `bin` stage to discretize a continuous numerical field or timestamp into separate buckets, or "bins." This is commonly used to group data into ranges, like age groups or time intervals, for aggregation and analysis. | docs/xql/readme/stages/bin.md
call | stage | Use the `call` stage to reference and execute a saved query from the Query Library as a sub-query within your current XQL query. | docs/xql/readme/stages/call.md
comp | stage | Use the `comp` stage (short for computation) to perform aggregation functions on your dataset. | docs/xql/readme/stages/comp.md
config | stage | Use the `config` stage to configure the behavior of your query, specifically controlling case sensitivity and the execution time frame. | docs/xql/readme/stages/config.md
dataset | stage | Use the `dataset` stage to explicitly define the data table your XQL query will retrieve records from. | docs/xql/readme/stages/dataset.md
dedup | stage | Use the `dedup` stage to eliminate redundant records from your query's result set, ensuring that each returned record or combination of field values is unique. | docs/xql/readme/stages/dedup.md
fields | stage | Use the `fields` stage to precisely define the columns that are returned in your XQL query result set. | docs/xql/readme/stages/fields.md
filter | stage | Use the `filter` stage to precisely narrow down the data records returned by your query. | docs/xql/readme/stages/filter.md
iploc | stage | Use the `iploc` stage to enrich event data by associating IPv4 addresses with predefined geolocation attributes. | docs/xql/readme/stages/iploc.md
join | stage | Use the `join` stage to combine the results of two queries into a single result set based on a specified condition. | docs/xql/readme/stages/join.md
limit | stage | Use the `limit` stage to explicitly set the upper bound for the number of records returned by an XQL query. | docs/xql/readme/stages/limit.md
pivot | stage | Use the `pivot` stage to rotate row-level data into columns, aligning with BigQuery's native `PIVOT` operator. | docs/xql/readme/stages/pivot.md
preset | stage | Use the `preset` stage to specify a predefined collection of fields from the `xdr_data` dataset as your data source, optimized for analyzing specific types of network or endpoint activity. | docs/xql/readme/stages/presets.md
replacenull | stage | Use the `replacenull` stage to ensure data completeness by replacing null (or null-equivalent) values within a specified field with a default value. | docs/xql/readme/stages/replacenull.md
search | stage | Use the `search` stage to perform free-text string searching across your ingested data, allowing you to find specified text strings within fields of single or multiple datasets. | docs/xql/readme/stages/search.md
sort | stage | Use the `sort` stage to identify the sort order for records returned in the result set. | docs/xql/readme/stages/sort.md
switch | stage | > **Note:** #### Licenses > > **Note:** Requires any XSIAM license with the Data Pipeline add-on. | docs/xql/readme/stages/switch.md
tag | stage | Use the `tag` stage to augment your data by adding custom labels to records. | docs/xql/readme/stages/tag.md
target | stage | Use the `target` stage to persist the results of your query to a new or existing dataset or lookup table. | docs/xql/readme/stages/target.md
top | stage | Use the `top` stage to identify and return the most frequently occurring (or highest-sum) elements for a given field. | docs/xql/readme/stages/top.md
transaction | stage | Use the `transaction` stage to group related events into logical sequences or "transactions" based on specified fields. | docs/xql/readme/stages/transaction.md
transpose | stage | Use the `transpose` stage to turn rows into columns. | docs/xql/readme/stages/transpose.md
union | stage | Use the `union` stage to combine the result sets of two queries into a single, unified result set. | docs/xql/readme/stages/union.md
view | stage | Use the `view` stage to customize how your query results are displayed, enabling highlighting, graphing, and column reordering. | docs/xql/readme/stages/view.md
windowcomp | stage | Use the `windowcomp` stage (short for window computation) to perform analytic (window) functions over a defined window of rows without collapsing or reducing the dataset. | docs/xql/readme/stages/windowcomp.md

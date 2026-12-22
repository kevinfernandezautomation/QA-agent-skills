# Partitioning and step rules

Read this in Steps 2–5 of boundary-value-analysis, while you partition data and decide which values count as boundaries. Sources: ISTQB CTFL v4.0.1 sections 4.2.1 and 4.2.2. Statements marked "(practice note)" go beyond the syllabi.

## 1. Rules for partitions

- A partition is a set of values the test object is expected to process in the same way. If one value in it reveals a defect, any other value of it should reveal the same defect, so one test per partition suffices for equivalence partitioning [FL-4.2.1].
- Partitions must be non-empty sets and must not overlap [FL-4.2.1]. A value that appears to belong to two partitions means a partition is wrongly defined or the test basis is ambiguous; record a test basis defect.
- Partitions may be continuous or discrete, ordered or unordered, finite or infinite, and exist for any data element, including outputs and time-related values [FL-4.2.1].
- A partition with valid values is a valid partition and one with invalid values is an invalid partition. Two common meanings exist; pick one and state it [FL-4.2.1]:
    - valid = the test object should process the value; invalid = it should ignore or reject it;
    - valid = the specification defines the processing; invalid = no processing is defined.
- The two meanings can differ for values that the specification says are rejected with a message. Under the first meaning they are invalid; under the second they are valid, because the processing is defined. Say which you use, because it changes which partitions are called invalid and which expected results you write (practice note).
- Equivalence partitioning coverage = partitions exercised ÷ partitions identified, counting valid and invalid ones [FL-4.2.1].

## 2. Step per type of data (practice note)

BVA needs the closest neighbour of a boundary value. Fix the step first.

| Data | Step | Notes |
|---|---|---|
| Integer | 1 | Include the limits of the declared type if the interface can deliver them. |
| Decimal with d places | The smallest unit at that precision (0.01 for two places) | Use the precision the test object stores or compares, not the one it displays. If unknown, assume and record it. |
| Quantity allowed only in multiples of a pack size | The pack size for valid values | In-between values form invalid partitions (see section 5). |
| Text length or collection size | 1 character or element | Length 0 is a partition of its own (empty). A length cannot be negative, so drop that neighbour. |
| Date | 1 day, or the stated resolution | Month ends, year ends and leap days are boundaries only if the test basis treats them differently. |
| Time of day or timestamp | 1 unit of the stated resolution | Name the time zone and the clock rule if relevant. |
| Ordered discrete levels (e.g. grade 1–5) | 1 level | Treat as integers. |
| Floating point values with no stated precision | Not decidable | Ask for the precision; if impossible, assume one and record the assumption with its risk. |

## 3. Choosing partitions for common situations (practice note)

| Situation | Partitions |
|---|---|
| Range "from a to b inclusive" | below a (invalid), a–b (valid), above b (invalid) |
| "More than a" with no upper limit | up to and including a (invalid or other), above a; the top end is unbounded (see section 4) |
| Different outcome per band (e.g. 0–999, 1000–4999, 5000 and over) | one partition per band; boundary values at every band edge |
| Length 1–20 characters | length 0, 1–20, 21 and more; add type limits if the field has a hard maximum |
| Required field | empty (invalid), non-empty valid |
| Exact value required (equals k) | below k, exactly k, above k; the middle partition has one value, so its minimum and maximum are both k |
| Excluded value (not equal to k) | below k, k itself, above k; both outer partitions are valid |
| Date range | before start, within, after end |
| Count limits (at most n items) | 0 items, 1 to n, n+1 or more |

For several data elements, partition each separately. Do not build the cross product; combinations are the job of decision-table-testing or combinatorial-testing.

## 4. Ends with no stated limit (practice note)

- A partition such as "101 or more" has a minimum (101) but no maximum, so it has one boundary value.
- Look for a limit that the data type, storage, protocol, database column or user interface imposes. If one exists, treat it as a boundary value, cite where it comes from, and add the matching coverage items. If none is found, do not invent one; record an assumption that the end is unbounded.
- A very large value that merely "feels" big is an extra test idea, not a boundary value.

## 5. Gaps and order (BVA gate)

BVA applies only to ordered partitions in which any value between two members is also a member [FL-4.2.2].

- A "partition" that skips values, such as 1–10 and 20–30 processed alike, is two partitions with a gap between them. Split them and treat the values between as a further partition (valid or invalid by the test basis).
- Unordered data (payment type, file type) offers no neighbours. Cover each value with equivalence partitioning only.
- A set of values that are ordered but not contiguous in the data type, such as allowed sizes 5, 10 and 20, is handled by listing each allowed size as a partition and the in-between values as invalid partitions (practice note).

## 6. Boundary values and neighbours

- The minimum and the maximum of every partition are its boundary values, for valid and invalid partitions alike [FL-4.2.2].
- A boundary value of one partition has a neighbour in the next partition, which is usually the boundary value of that partition. In 2-value BVA this makes the set of coverage items equal to the set of boundary values.
- In 3-value BVA the extra neighbours are the values one step beyond each boundary value, on the outside as well as the inside of the partition. Where a neighbour coincides with another boundary value or neighbour, count it once.
- Boundaries of partitions that adjoin each other share their neighbours. In the integer example 1–100, the values 100 and 101 are each other's closest neighbour.

## 7. Outputs and derived values (practice note)

- Output partitions come from the test basis (for example bands of a computed result). Their boundary values are output values; choose inputs that produce them and list those inputs as test data.
- When a boundary output cannot be produced exactly because of rounding or granularity, test the closest producible values on each side and record the deviation.
- For a value computed from several inputs, partition the computed value and decide whether the test basis expresses the partitions in terms of the inputs. If it does, domain testing finds the defects in how the inputs enter the computation (see domain-testing-extension.md).

## 8. Special values that deserve their own partition (practice note)

Add a partition when the test basis treats the value differently from its neighbours: zero, empty or missing input, a null marker, a negative number where only positives are meant, the maximum a field can physically hold, and values that need special formatting (leading or trailing spaces). Add it only when the test basis supports it; do not pad the model with imagined partitions.

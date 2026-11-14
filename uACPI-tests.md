A list of the uACPI test cases and their status when run on the `acpi` crate.

Test `acpi` commit: [c0edece](https://github.com/martin-hughes/acpi/commit/c0edecef62bcac6ce3f783540099190bafadadda)

# Passing

These tests pass when run using the uACPI test runner:

* [1/68] address-spaces-work.aml:Support for various address spaces works OK in 0.53s
* [2/68] copy-object-self.aml:CopyObject on yourself works OK in 0.53s - although I think this is a false positive.
* [3/68] eval-supports-plain-objects.aml:Eval supports plain objects OK in 0.52s
* [4/68] mutex-2.aml:Out of order mutex release OK in 0.52s
* [5/68] mutex-1.aml:Automatic mutex release OK in 0.52s
* [6/68] global-lock.aml:Global lock works OK in 0.53s
* [7/68] local0.aml:Return Integer Using Local0 OK in 0.52s
* [8/68] complex-package.aml:Nested Package Doesn't Leak Memory OK in 0.54s
* [9/68] multilevel_ref.aml:Multilevel reference w/ Increment OK in 0.52s
* [10/68] copy-a-method.aml:Copy a local method and execute it OK in 0.53s
* [11/68] method-calls.aml:Call methods with every ArgX OK in 0.52s
* [12/68] empty-objects.aml:Empty objects behave correctly OK in 0.53s
* [13/68] local0_string.aml:Return String Using Local0 OK in 0.52s
* [14/68] event.aml:Event signal & wait OK in 0.53s
* [15/68] object-api-works.aml:Public API for object mutation works OK in 0.07s
* [16/68] references-10.aml:Recursively modify ArgX OK in 0.07s
* [17/68] references-3.aml:Call-by-value w/ Store() modifies strings through a reference OK in 0.08s
* [18/68] return0_indirect.aml:Return Integer 0 (Indirect) OK in 0.07s
* [19/68] mutex-3.aml:Recursive mutex OK in 0.10s
* [20/68] ref_modify_via_method_call.aml:Modify Local0 Using Arg0 OK in 0.08s
* [21/68] return_0xdead_double_indirect.aml:Return Integer 0xDEAD (Double Indirect) OK in 0.07s
* [22/68] references-8.aml:ArgX reference is not rebindable via Store OK in 0.08s
* [23/68] references-0.aml:Call-by-value w/ Store() doesn't modify Local OK in 0.09s
* [24/68] references-9.aml:Modification via LocalX reference implict-casts (string->int64) OK in 0.08s
* [25/68] return1_using_ifs.aml:Return Integer 1 Using Ifs OK in 0.08s
* [26/68] references-4.aml:Call-by-value w/ Store() does NOT modify integers even through a reference OK in 0.09s
* [27/68] return_byte.aml:Return Integer (Byte 0xCA) OK in 0.08s
* [28/68] return_dword.aml:Return Integer (DWord 0xCAFEBABE) OK in 0.09s
* [29/68] return_qword.aml:Return Integer (QWord 0xCAFEBABEDEADC0DE) OK in 0.07s
* [30/68] return_word.aml:Return Integer (Word 0xCAFE) OK in 0.09s
* [31/68] sleep.aml:Sleep & Stall OK in 0.08s
* [32/68] while-break.aml:While With Break OK in 0.06s
* [33/68] to-x.aml:ToX produces correct results OK in 0.07s
* [34/68] while-dec-inc.aml:Increment/Decrement With While OK in 0.06s
* [35/68] while-continue.aml:While With Continue OK in 0.07s

# Expected Failures:

* [14/68] infinite-recursion.aml:Infinite recursion eventually ends FAILED in 0.53s - we return an error, whereas uACPI attempts to continue parsing
* [17/68] osi.aml:_OSI works correctly FAILED in 0.08s - the test detects that it is not running in uACPI and errors out. `osi.aml` in the crate covers the same ground
* [15/68] notifications-and-requests.aml:Notifications & Requests FAILED in 0.08s - upon receiving a Fatal op, we return a fatal error in an `AmlError`, whereas uACPI continues parsing.

# Failing

* [2/68] bogus-pci.aml:Access to non-existent PCI devices should work FAILED in 0.53s
* [3/68] duplicate-named.aml:Duplicate named objects are skipped correctly FAILED in 0.52s
* [4/68] indices-1.aml:Dump Package Contents FAILED in 0.52s
* [4/68] indices-0.aml:Buffer Indices FAILED in 0.52s
* [6/68] copy-object-to-predefined.aml:CopyObject to predefined works FAILED in 0.53s
* [6/68] copy-object-opregion.aml:CopyObject with Operation Region works FAILED in 0.53s
* [7/68] indices-2.aml:Package Indices w/ References FAILED in 0.52s
* [12/68] concat-res.aml:Concatenate Resources FAILED in 0.54s
* [12/68] increment-fields.aml:Increment And Decrement Fields & Indices FAILED in 0.53s
* [15/68] read-fields-on-deref.aml:DerefOf reads field objects FAILED in 0.07s
* [17/68] read-from-deleted-field.aml:IO from deleted fields doesn't crash FAILED in 0.08s
* [18/68] references-1.aml:Call-by-value w/ CopyObject() doesn't modify Local FAILED in 0.08s
* [18/68] ref_modify_indirect.aml:Modify Local0 Using RefOf Local1 FAILED in 0.07s
* [19/68] references-7.aml:ArgX non-reference is rebindable FAILED in 0.08s
* [23/68] references-6.aml:ArgX reference is not rebindable via CopyObject FAILED in 0.09s
* [27/68] reg-devices.aml:_REG gets called correctly FAILED in 0.09s
* [27/68] references-5.aml:LocalX reference is rebindable via CopyObject FAILED in 0.10s
* [29/68] scope.aml:Scopes and undefined references FAILED in 0.07s
* [30/68] store-copies-buffer.aml:Store Copies The Buffer FAILED in 0.07s
* [30/68] table-loading-2.aml:Recursive table loads FAILED in 0.06s
* [30/68] table-loading-0.aml:Load tables from buffers FAILED in 0.07s
* [30/68] table-loading-1.aml:Load tables from opregions & fields FAILED in 0.07s
* [30/68] table-overrides.aml:Table overrides work FAILED in 0.06s
* [30/68] table-loading-4.aml:LoadTable scoping rules are correct FAILED in 0.06s
* [34/68] table-loading-5.aml:Load/LoadTable handle bogus-sized tables correctly FAILED in 0.07s
* [34/68] table-loading-3.aml:Recursive table loads with LoadTable FAILED in 0.08s
* [34/68] 2080-buffer-writes.aml:(generated) Writes to buffer fields FAILED in 0.06s
* [34/68] 2080-buffer-reads.aml:(generated) Reads from buffer fields FAILED in 0.06s
* [35/68] to-integer.aml:ToInteger produces correct results FAILED in 0.07s
* [35/68] unresolved-paths.aml:Unresolved paths don't error out when needed FAILED in 0.07s

# Not tested

These tests were added after I checked the files above:

* tests/test-cases/bad-opcodes.asl
* tests/test-cases/duplicate-fields-existing-name.asl
* tests/test-cases/duplicate-fields.asl
* tests/test-cases/empty-buffer-conversions.asl
* tests/test-cases/empty-buffer-fields.asl
* tests/test-cases/empty-buffers.asl
* tests/test-cases/empty-fields.asl
* tests/test-cases/event-api-vs-work.asl
* tests/test-cases/event-reset.asl
* tests/test-cases/field-io-vs-copy-object.asl
* tests/test-cases/fields-are-never-replaced.asl
* tests/test-cases/global-lock-is-shared-with-firmware.asl
* tests/test-cases/gpe-block-without-fadt-gpes.asl
* tests/test-cases/gpe-blocks.asl
* tests/test-cases/gpe-handlers.asl
* tests/test-cases/gpe-wake.asl
* tests/test-cases/index-bank-fields.asl
* tests/test-cases/index-references.asl
* tests/test-cases/io-port-filter.asl
* tests/test-cases/named-references-are-aliases.asl
* tests/test-cases/notify-handlers-vs-work.asl
* tests/test-cases/notify-install-oom.asl
* tests/test-cases/package-reference-cycle.asl
* tests/test-cases/pci-config-write-filter.asl
* tests/test-cases/pci-devices-below-bridges.asl
* tests/test-cases/pci-regions-track-bridges.asl
* tests/test-cases/reference-cycle-check-shared-objects.asl
* tests/test-cases/reference-cycle-via-reg.asl
* tests/test-cases/reg-disconnect-access.asl
* tests/test-cases/reg-orphan-ec.asl
* tests/test-cases/reg-vs-copy-object.asl
* tests/test-cases/state-reset-vs-gpes.asl
* tests/test-cases/state-reset-vs-notifications.asl
* tests/test-cases/store-via-argx-to-namespace-objects.asl
* tests/test-cases/string-and-buffer-stores-to-fields.asl
* tests/test-cases/sync-objects-vs-copy-object.asl
* tests/test-cases/while-break-deep.asl
* tests/test-cases/while-continue-deep.asl

## bogus-pci.aml

```
STDOUT FOR bogus-pci.aml:Access to non-existent PCI devices should work:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\bogus-pci.aml"... Failed (ParseFail(HostError("Unexpected MAIN result: Integer(0), expected: Integer(18446744073709551615)")))
	Namespace: 
	    \:
	    ├── MAIN: Method
	    ├── PCI0: Device
	    │   ├── XHCI: Device
	    │   │   ├── HREG: OpRegion { space: PciConfig, base: 16, length: 240, parent_device_path: AmlName([Root, Segment("PCI0"), Segment("XHCI")]) }
	    │   │   ├── REG0: FieldUnit
	    │   │   ├── REG1: FieldUnit
	    │   │   ├── REG2: FieldUnit
	    │   │   └── _ADR: Integer(196610)
	    │   ├── _HID: String("PNP0A03")
	    │   └── _SEG: Integer(57005)
	    ├── _GL_: Mutex
	    ├── _OSI: NativeMethod
	    ├── _OS_: String("Microsoft Windows NT")
	    ├── _REV: Integer(2)
	    ├── _GPE:
	    ├── _PR_:
	    ├── _SB_:
	    ├── _SI_:
	    └── _TZ_:
	
	Summary:
		C:\Programming\uACPI\tests\bin\bogus-pci.aml      : PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR bogus-pci.aml:Access to non-existent PCI devices should work:
	 ERROR aml_test_tools > Unexpected MAIN result: Integer(0), expected: Integer(18446744073709551615)
```

## duplicate-named.aml

```
STDOUT FOR duplicate-named.aml:Duplicate named objects are skipped correctly:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\duplicate-named.aml"... Failed (ParseFail(ObjectDoesNotExist(AmlName([Root, Segment("ZOO_")]))))
	Namespace: 
	    \:
	    ├── FOO_: Device
	    │   └── BAR_: ThermalZone
	    │       └── TEST: Device
	    │           └── _HID: Integer(218943553)
	    ├── MAIN: String("\u{1}")
	    ├── TEST: Device
	    ├── _GL_: Mutex
	    ├── _OSI: NativeMethod
	    ├── _OS_: String("Microsoft Windows NT")
	    ├── _REV: Integer(2)
	    ├── _GPE:
	    ├── _PR_:
	    ├── _SB_:
	    ├── _SI_:
	    └── _TZ_:
	
	Summary:
		C:\Programming\uACPI\tests\bin\duplicate-named.aml: PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR duplicate-named.aml:Duplicate named objects are skipped correctly:
```

## indicies-1.aml

```
STDOUT FOR indices-1.aml:Dump Package Contents:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\indices-1.aml"... Failed (ParseFail(InvalidNameSeg([255, 255, 255, 255])))
	Namespace: 
	    \:
	    ├── DUMP: Method
	    ├── MAIN: Method
	    ├── _GL_: Mutex
	    ├── _OSI: NativeMethod
	    ├── _OS_: String("Microsoft Windows NT")
	    ├── _REV: Integer(2)
	    ├── _GPE:
	    ├── _PR_:
	    ├── _SB_:
	    ├── _SI_:
	    └── _TZ_:
	
	Summary:
		C:\Programming\uACPI\tests\bin\indices-1.aml      : PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR indices-1.aml:Dump Package Contents:
```

## indicies-0.aml

```
STDOUT FOR indices-0.aml:Buffer Indices:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\indices-0.aml"... Panicked
	Summary:
		C:\Programming\uACPI\tests\bin\indices-0.aml      : PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR indices-0.aml:Buffer Indices:
	
	thread 'main' (17672) panicked at src\aml\mod.rs:2489:38:
	explicit panic
	note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

## copy-object-to-predefined.aml

```
STDOUT FOR copy-object-to-predefined.aml:CopyObject to predefined works:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\copy-object-to-predefined.aml"... Panicked
	Summary:
		C:\Programming\uACPI\tests\bin\copy-object-to-predefined.aml: PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR copy-object-to-predefined.aml:CopyObject to predefined works:
	
	thread 'main' (13020) panicked at src\aml\namespace.rs:281:9:
	assertion `left != right` failed
	  left: AmlName([Root])
	 right: AmlName([Root])
	note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

## copy-object-opregion.aml

```
STDOUT FOR copy-object-opregion.aml:CopyObject with Operation Region works:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\copy-object-opregion.aml"... Panicked
	Summary:
		C:\Programming\uACPI\tests\bin\copy-object-opregion.aml: PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR copy-object-opregion.aml:CopyObject with Operation Region works:
	
	thread 'main' (16120) panicked at src\aml\mod.rs:2678:72:
	explicit panic
	note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

## indicies-2.aml

```
STDOUT FOR indices-2.aml:Package Indices w/ References:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\indices-2.aml"... Failed (ParseFail(InvalidImplicitCast { from: Integer, to: Reference }))
	Namespace: 
	    \:
	    ├── MAIN: Method
	    ├── TEST: Method
	    ├── _GL_: Mutex
	    ├── _OSI: NativeMethod
	    ├── _OS_: String("Microsoft Windows NT")
	    ├── _REV: Integer(2)
	    ├── _GPE:
	    ├── _PR_:
	    ├── _SB_:
	    ├── _SI_:
	    └── _TZ_:
	
	Summary:
		C:\Programming\uACPI\tests\bin\indices-2.aml      : PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR indices-2.aml:Package Indices w/ References:
```

## concat-res.aml

```
STDOUT FOR concat-res.aml:Concatenate Resources:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\concat-res.aml"... Failed (ParseFail(ObjectNotOfExpectedType { expected: Buffer, got: Reference }))
	Namespace: 
	    \:
	    ├── BUF0: Buffer([88, d, 0, 2, c, 0, 0, 0, 0, 0, ff, 0, 0, 0, 0, 1, 87, 23, 0, 1, c, 3, 0, 0, 0, 0, 0, 0, 0, 0, f7, c, 0, 0, 0, 0, 0, 0, f8, c, 0, 0, 1, 5c, 53, 4f, 4d, 45, 2e, 50, 41, 54, 48, 0, 47, 1, f8, c, f8, c, 1, 8, 87, 2e, 0, 0, c, 3, 0, 0, 0, 0, 0, 0, a, 0, ff, ff, b, 0, 0, 0, 0, 0, 0, 0, 2, 0, 7b, 5e, 5e, 5e, 5e, 5e, 5e, 5e, 5e, 5e, 41, 4e, 4f, 54, 2e, 45, 52, 2e, 50, 41, 54, 48, 0, 79, 0])
	    ├── CHEK: Method
	    ├── IIC0: Buffer([8e, 1e, 0, 2, 0, 1, 2, 0, 0, 1, 6, 0, 80, 1a, 6, 0, 0, 0, 5c, 5f, 53, 42, 2e, 50, 43, 49, 30, 2e, 49, 32, 43, 30, 0, 79, 0])
	    ├── MAIN: Method
	    ├── RBUF: Buffer([8e, 1e, 0, 2, 0, 1, 2, 0, 0, 1, 6, 0, 80, 1a, 6, 0, 29, 0, 5c, 5f, 53, 42, 2e, 50, 43, 49, 30, 2e, 49, 32, 43, 30, 0, 8c, 25, 0, 1, 0, 1, 0, 0, 0, 3, 0, 0, 0, 0, 17, 0, 0, 19, 0, 28, 0, 0, 0, 2a, 1, 5c, 5f, 53, 42, 2e, 50, 43, 49, 30, 2e, 47, 50, 49, 30, 0, 8c, 25, 0, 1, 1, 1, 0, 2, 0, 0, 0, 0, 0, 0, 17, 0, 0, 19, 0, 28, 0, 0, 0, 2f, 0, 5c, 5f, 53, 42, 2e, 50, 43, 49, 30, 2e, 47, 50, 49, 30, 0, 8c, 25, 0, 1, 1, 1, 0, 2, 0, 0, 0, 0, 0, 0, 17, 0, 0, 19, 0, 28, 0, 0, 0, 24, 1, 5c, 5f, 53, 42, 2e, 50, 43, 49, 30, 2e, 47, 50, 49, 30, 0, 79, 0])
	    ├── _GL_: Mutex
	    ├── _OSI: NativeMethod
	    ├── _OS_: String("Microsoft Windows NT")
	    ├── _REV: Integer(2)
	    ├── _GPE:
	    ├── _PR_:
	    ├── _SB_:
	    ├── _SI_:
	    └── _TZ_:
	
	Summary:
		C:\Programming\uACPI\tests\bin\concat-res.aml     : PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR concat-res.aml:Concatenate Resources:
```

## increment-fields.aml

```
STDOUT FOR increment-fields.aml:Increment And Decrement Fields & Indices:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\increment-fields.aml"... Failed (ParseFail(ObjectNotOfExpectedType { expected: Integer, got: BufferField }))
	Namespace: 
	    \:
	    ├── BROK: Method
	    ├── MAIN: Method
	    ├── _GL_: Mutex
	    ├── _OSI: NativeMethod
	    ├── _OS_: String("Microsoft Windows NT")
	    ├── _REV: Integer(2)
	    ├── _GPE:
	    ├── _PR_:
	    ├── _SB_:
	    ├── _SI_:
	    └── _TZ_:
	
	Summary:
		C:\Programming\uACPI\tests\bin\increment-fields.aml: PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR increment-fields.aml:Increment And Decrement Fields & Indices:
```

## read-fields-on-deref.aml

```
STDOUT FOR read-fields-on-deref.aml:DerefOf reads field objects:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\read-fields-on-deref.aml"... Failed (ParseFail(ObjectNotOfExpectedType { expected: Integer, got: String }))
	Namespace: 
	    \:
	    ├── FILD: FieldUnit
	    ├── MAIN: Integer(255)
	    ├── MYRE: OpRegion { space: SystemMemory, base: 0, length: 128, parent_device_path: AmlName([Root]) }
	    ├── _GL_: Mutex
	    ├── _OSI: NativeMethod
	    ├── _OS_: String("Microsoft Windows NT")
	    ├── _REV: Integer(2)
	    ├── _GPE:
	    ├── _PR_:
	    ├── _SB_:
	    ├── _SI_:
	    └── _TZ_:
	
	Summary:
		C:\Programming\uACPI\tests\bin\read-fields-on-deref.aml: PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR read-fields-on-deref.aml:DerefOf reads field objects:
```

## read-from-deleted-field.aml

```
STDOUT FOR read-from-deleted-field.aml:IO from deleted fields doesn't crash:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\read-from-deleted-field.aml"... Failed (ParseFail(LibUnimplemented))
	Namespace: 
	    \:
	    ├── MAIN: Integer(18446744073709551615)
	    ├── _GL_: Mutex
	    ├── _OSI: NativeMethod
	    ├── _OS_: String("Microsoft Windows NT")
	    ├── _REV: Integer(2)
	    ├── _GPE:
	    ├── _PR_:
	    ├── _SB_:
	    ├── _SI_:
	    └── _TZ_:
	
	Summary:
		C:\Programming\uACPI\tests\bin\read-from-deleted-field.aml: PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR read-from-deleted-field.aml:IO from deleted fields doesn't crash:
```

## references-1.aml

```
STDOUT FOR references-1.aml:Call-by-value w/ CopyObject() doesn't modify Local:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\references-1.aml"... Failed (ParseFail(HostError("Unexpected MAIN result: Integer(3735928559), expected: String(\"MyString\")")))
	Namespace: 
	    \:
	    ├── MAIN: Method
	    ├── TEST: Method
	    ├── _GL_: Mutex
	    ├── _OSI: NativeMethod
	    ├── _OS_: String("Microsoft Windows NT")
	    ├── _REV: Integer(2)
	    ├── _GPE:
	    ├── _PR_:
	    ├── _SB_:
	    ├── _SI_:
	    └── _TZ_:
	
	Summary:
		C:\Programming\uACPI\tests\bin\references-1.aml   : PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR references-1.aml:Call-by-value w/ CopyObject() doesn't modify Local:
	 ERROR aml_test_tools > Unexpected MAIN result: Integer(3735928559), expected: String("MyString")
```

## ref_modify_indirect.aml

```
STDOUT FOR ref_modify_indirect.aml:Modify Local0 Using RefOf Local1:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\ref_modify_indirect.aml"... Failed (ParseFail(InvalidOperationOnObject { op: Store, typ: Uninitialized }))
	Namespace: 
	    \:
	    ├── MAIN: Method
	    ├── _GL_: Mutex
	    ├── _OSI: NativeMethod
	    ├── _OS_: String("Microsoft Windows NT")
	    ├── _REV: Integer(2)
	    ├── _GPE:
	    ├── _PR_:
	    ├── _SB_:
	    ├── _SI_:
	    └── _TZ_:
	
	Summary:
		C:\Programming\uACPI\tests\bin\ref_modify_indirect.aml: PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR ref_modify_indirect.aml:Modify Local0 Using RefOf Local1:
```

## references-7.aml

```
STDOUT FOR references-7.aml:ArgX non-reference is rebindable:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\references-7.aml"... Failed (ParseFail(HostError("Unexpected MAIN result: String(\"Hello World\"), expected: String(\"MyString\")")))
	Namespace: 
	    \:
	    ├── MAIN: Method
	    ├── TES0: Method
	    ├── TES1: Method
	    ├── _GL_: Mutex
	    ├── _OSI: NativeMethod
	    ├── _OS_: String("Microsoft Windows NT")
	    ├── _REV: Integer(2)
	    ├── _GPE:
	    ├── _PR_:
	    ├── _SB_:
	    ├── _SI_:
	    └── _TZ_:
	
	Summary:
		C:\Programming\uACPI\tests\bin\references-7.aml   : PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR references-7.aml:ArgX non-reference is rebindable:
	 ERROR aml_test_tools > Unexpected MAIN result: String("Hello World"), expected: String("MyString")
```

## references-6.aml

```
STDOUT FOR references-6.aml:ArgX reference is not rebindable via CopyObject:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\references-6.aml"... Failed (ParseFail(HostError("Unexpected MAIN result: String(\"MyString\"), expected: Integer(3735928559)")))
	Namespace: 
	    \:
	    ├── MAIN: Method
	    ├── TEST: Method
	    ├── _GL_: Mutex
	    ├── _OSI: NativeMethod
	    ├── _OS_: String("Microsoft Windows NT")
	    ├── _REV: Integer(2)
	    ├── _GPE:
	    ├── _PR_:
	    ├── _SB_:
	    ├── _SI_:
	    └── _TZ_:
	
	Summary:
		C:\Programming\uACPI\tests\bin\references-6.aml   : PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR references-6.aml:ArgX reference is not rebindable via CopyObject:
	 ERROR aml_test_tools > Unexpected MAIN result: String("MyString"), expected: Integer(3735928559)
```

## reg-devices.aml

```
STDOUT FOR reg-devices.aml:_REG gets called correctly:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\reg-devices.aml"... Failed (ParseFail(HostError("Unexpected MAIN result: Integer(2), expected: Integer(0)")))
	Namespace: 
	    \:
	    ├── MAIN: Method
	    ├── PCI0: Device
	    │   ├── HPET: Device
	    │   │   ├── LOLX: OpRegion { space: SystemMemory, base: 3735928559, length: 123, parent_device_path: AmlName([Root, Segment("PCI0"), Segment("HPET")]) }
	    │   │   ├── _HID: String("PNP0103")
	    │   │   └── _REG: Method
	    │   ├── STAT: Integer(0)
	    │   ├── UHCI: Device
	    │   │   ├── TEST: Method
	    │   │   │   ├── PCIR: OpRegion { space: PciConfig, base: 0, length: 255, parent_device_path: AmlName([Root, Segment("PCI0"), Segment("UHCI"), Segment("TEST")]) }
	    │   │   │   ├── REG0: FieldUnit
	    │   │   │   └── _REG: Method
	    │   │   └── _ADR: Integer(65551)
	    │   ├── _BBN: Integer(16)
	    │   ├── _CID: Method
	    │   ├── _HID: String("PNP0000")
	    │   └── _SEG: Integer(1)
	    ├── PCI1: Device
	    │   ├── STAT: Integer(0)
	    │   ├── XHCI: Device
	    │   │   ├── HREG: OpRegion { space: PciConfig, base: 4, length: 240, parent_device_path: AmlName([Root, Segment("PCI1"), Segment("XHCI")]) }
	    │   │   ├── REG2: FieldUnit
	    │   │   ├── WRIT: Method
	    │   │   ├── _ADR: Integer(196610)
	    │   │   └── _REG: Method
	    │   └── _HID: String("PNP0A03")
	    ├── RET_: Integer(1)
	    ├── _GL_: Mutex
	    ├── _OSI: NativeMethod
	    ├── _OS_: String("Microsoft Windows NT")
	    ├── _REV: Integer(2)
	    ├── _GPE:
	    ├── _PR_:
	    ├── _SB_:
	    ├── _SI_:
	    └── _TZ_:
	
	Summary:
		C:\Programming\uACPI\tests\bin\reg-devices.aml    : PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR reg-devices.aml:_REG gets called correctly:
	 ERROR aml_test_tools > Unexpected MAIN result: Integer(2), expected: Integer(0)
```

## references-5.aml

```
STDOUT FOR references-5.aml:LocalX reference is rebindable via CopyObject:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\references-5.aml"... Failed (ParseFail(HostError("Unexpected MAIN result: String(\"Modified String\"), expected: String(\"Modified\")")))
	Namespace: 
	    \:
	    ├── MAIN: Method
	    ├── TEST: Method
	    ├── _GL_: Mutex
	    ├── _OSI: NativeMethod
	    ├── _OS_: String("Microsoft Windows NT")
	    ├── _REV: Integer(2)
	    ├── _GPE:
	    ├── _PR_:
	    ├── _SB_:
	    ├── _SI_:
	    └── _TZ_:
	
	Summary:
		C:\Programming\uACPI\tests\bin\references-5.aml   : PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR references-5.aml:LocalX reference is rebindable via CopyObject:
	 ERROR aml_test_tools > Unexpected MAIN result: String("Modified String"), expected: String("Modified")
```

## scopes.aml

```
STDOUT FOR scope.aml:Scopes and undefined references:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\scope.aml"... Failed (ParseFail(LevelDoesNotExist(AmlName([Root, Segment("PATH")]))))
	Namespace: 
	    \:
	    ├── MAIN: Integer(0)
	    ├── _GL_: Mutex
	    ├── _OSI: NativeMethod
	    ├── _OS_: String("Microsoft Windows NT")
	    ├── _REV: Integer(2)
	    ├── _GPE:
	    ├── _PR_:
	    ├── _SB_:
	    ├── _SI_:
	    └── _TZ_:
	
	Summary:
		C:\Programming\uACPI\tests\bin\scope.aml          : PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR scope.aml:Scopes and undefined references:
```

## store-copies-buffer.aml

```
STDOUT FOR store-copies-buffer.aml:Store Copies The Buffer:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\store-copies-buffer.aml"... Failed (ParseFail(InvalidOperationOnObject { op: Store, typ: Uninitialized }))
	Namespace: 
	    \:
	    ├── MAIN: Method
	    ├── MODF: Method
	    ├── _GL_: Mutex
	    ├── _OSI: NativeMethod
	    ├── _OS_: String("Microsoft Windows NT")
	    ├── _REV: Integer(2)
	    ├── _GPE:
	    ├── _PR_:
	    ├── _SB_:
	    ├── _SI_:
	    └── _TZ_:
	
	Summary:
		C:\Programming\uACPI\tests\bin\store-copies-buffer.aml: PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR store-copies-buffer.aml:Store Copies The Buffer:
```

## table-loading-2.aml

```
STDOUT FOR table-loading-2.aml:Recursive table loads:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\table-loading-2.aml"... Failed (ParseFail(InternalError("Operation has invalid argument types: [Argument::Namestring(object), Argument::Object(result)], in src\\aml\\mod.rs:921")))
	Namespace: 
	    \:
	    ├── MAIN: Method
	    ├── NUMA: Integer(0)
	    ├── NUMB: Integer(0)
	    ├── TABL: Buffer([53, 53, 44, 54, dc, 0, 0, 0, 1, 33, 75, 54, 45, 53, 54, 0, 54, 45, 53, 54, 54, 41, 42, 4c, f0, f0, f0, f0, 49, 4e, 54, 4c, 28, 6, 23, 20, a0, 22, 0, 15, 5c, 4e, 55, 4d, 41, 1, 0, 15, 5c, 4e, 55, 4d, 42, 1, 0, 15, 5c, 49, 54, 45, 4d, 1, 0, 15, 5c, 54, 41, 42, 4c, 1, 0, a0, 4b, 7, 95, 4e, 55, 4d, 42, a, a, a0, 10, 92, 5b, 12, 49, 54, 45, 4d, 0, 8, 49, 54, 45, 4d, a, 7b, 72, 4e, 55, 4d, 42, 1, 4e, 55, 4d, 42, 70, 5b, 20, 54, 41, 42, 4c, 0, 60, a0, 38, 92, 60, a0, 34, 92, 93, 4e, 55, 4d, 42, a, a, 70, c, ef, be, ad, de, 4e, 55, 4d, 41, 70, 73, 73, d, 54, 61, 62, 6c, 65, 20, 6c, 6f, 61, 64, 20, 0, 4e, 55, 4d, 42, 0, d, 20, 66, 61, 69, 6c, 65, 64, 0, 0, 5b, 31, a1, b, 72, 4e, 55, 4d, 41, 1, 4e, 55, 4d, 41, a4, 12, 7, 3, 1, a, 2, a, 3, 70, 12, 3, 1, 1, 60, 70, 71, 60, 61, 70, d, 48, 65, 6c, 6c, 6f, 20, 57, 6f, 72, 6c, 64, 0, 61])
	    ├── _GL_: Mutex
	    ├── _OSI: NativeMethod
	    ├── _OS_: String("Microsoft Windows NT")
	    ├── _REV: Integer(2)
	    ├── _GPE:
	    ├── _PR_:
	    ├── _SB_:
	    ├── _SI_:
	    └── _TZ_:
	
	Summary:
		C:\Programming\uACPI\tests\bin\table-loading-2.aml: PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR table-loading-2.aml:Recursive table loads:
```

## table-loading-0.aml

```
STDOUT FOR table-loading-0.aml:Load tables from buffers:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\table-loading-0.aml"... Failed (ParseFail(InternalError("Operation has invalid argument types: [Argument::Namestring(object), Argument::Object(result)], in src\\aml\\mod.rs:921")))
	Namespace: 
	    \:
	    ├── MAIN: Method
	    │   ├── TABL: Buffer([53, 53, 44, 54, 40, 0, 0, 0, 2, 86, 75, 54, 45, 53, 54, 0, 54, 45, 53, 54, 54, 41, 42, 4c, f0, f0, f0, f0, 49, 4e, 54, 4c, 31, 3, 22, 20, 14, 1b, 50, 52, 54, 30, 0, a4, 73, d, 48, 65, 6c, 6c, 6f, 20, 0, 5c, 2e, 4d, 41, 49, 4e, 57, 52, 4c, 44, 0])
	    │   └── WRLD: String("World")
	    ├── _GL_: Mutex
	    ├── _OSI: NativeMethod
	    ├── _OS_: String("Microsoft Windows NT")
	    ├── _REV: Integer(2)
	    ├── _GPE:
	    ├── _PR_:
	    ├── _SB_:
	    ├── _SI_:
	    └── _TZ_:
	
	Summary:
		C:\Programming\uACPI\tests\bin\table-loading-0.aml: PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR table-loading-0.aml:Load tables from buffers:
```

## table-loading-1.aml

```
STDOUT FOR table-loading-1.aml:Load tables from opregions & fields:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\table-loading-1.aml"... Failed (ParseFail(InternalError("Operation has invalid argument types: [Argument::Namestring(object), Argument::Object(result)], in src\\aml\\mod.rs:921")))
	Namespace: 
	    \:
	    ├── MAIN: Method
	    │   ├── COPY: FieldUnit
	    │   ├── TAB0: Buffer([53, 53, 44, 54, 40, 0, 0, 0, 2, 86, 75, 54, 45, 53, 54, 0, 54, 45, 53, 54, 54, 41, 42, 4c, f0, f0, f0, f0, 49, 4e, 54, 4c, 31, 3, 22, 20, 14, 1b, 50, 52, 54, 30, 0, a4, 73, d, 48, 65, 6c, 6c, 6f, 20, 0, 5c, 2e, 4d, 41, 49, 4e, 57, 52, 4c, 44, 0])
	    │   ├── TABR: OpRegion { space: SystemMemory, base: 3735928544, length: 64, parent_device_path: AmlName([Root, Segment("MAIN")]) }
	    │   └── WRLD: String("World")
	    ├── _GL_: Mutex
	    ├── _OSI: NativeMethod
	    ├── _OS_: String("Microsoft Windows NT")
	    ├── _REV: Integer(2)
	    ├── _GPE:
	    ├── _PR_:
	    ├── _SB_:
	    ├── _SI_:
	    └── _TZ_:
	
	Summary:
		C:\Programming\uACPI\tests\bin\table-loading-1.aml: PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR table-loading-1.aml:Load tables from opregions & fields:
```

## table-overrides.aml

```
STDOUT FOR table-overrides.aml:Table overrides work:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\table-overrides.aml"... Failed (ParseFail(InternalError("Operation has invalid argument types: [Argument::Namestring(object), Argument::Object(result)], in src\\aml\\mod.rs:921")))
	Namespace: 
	    \:
	    ├── MAIN: Method
	    ├── TAB0: Buffer([53, 53, 44, 54, 2a, 0, 0, 0, 1, e1, 75, 54, 45, 53, 54, 0, 44, 45, 4e, 59, 54, 41, 42, 4c, f0, f0, f0, f0, 49, 4e, 54, 4c, 28, 6, 23, 20, 8, 42, 55, 47, 5f, 1])
	    ├── TAB1: Buffer([53, 53, 44, 54, 30, 0, 0, 0, 1, cd, 75, 54, 45, 53, 54, 0, 4f, 56, 45, 52, 54, 41, 42, 4c, f0, f0, f0, f0, 49, 4e, 54, 4c, 25, 9, 20, 20, 8, 56, 41, 4c, 5f, d, 48, 65, 6c, 6c, 6f, 0])
	    ├── _GL_: Mutex
	    ├── _OSI: NativeMethod
	    ├── _OS_: String("Microsoft Windows NT")
	    ├── _REV: Integer(2)
	    ├── _GPE:
	    ├── _PR_:
	    ├── _SB_:
	    ├── _SI_:
	    └── _TZ_:
	
	Summary:
		C:\Programming\uACPI\tests\bin\table-overrides.aml: PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR table-overrides.aml:Table overrides work:
```

## table-loading-4.aml

```
STDOUT FOR table-loading-4.aml:LoadTable scoping rules are correct:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\table-loading-4.aml"... Failed (ParseFail(LibUnimplemented))
	Namespace: 
	    \:
	    ├── DEV0: Device
	    │   └── LRES: Integer(0)
	    ├── DEV1: Device
	    ├── DEV2: Device
	    │   └── LRES: Integer(123)
	    ├── LDTB: Method
	    ├── LRES: Integer(99)
	    ├── MAIN: Method
	    ├── SSDT: Integer(123)
	    ├── VAL_: Integer(1)
	    ├── _GL_: Mutex
	    ├── _OSI: NativeMethod
	    ├── _OS_: String("Microsoft Windows NT")
	    ├── _REV: Integer(2)
	    ├── _GPE:
	    ├── _PR_:
	    ├── _SB_:
	    │   └── DEV1: Device
	    │       ├── DEV1: Device
	    │       └── LRES: String("XX")
	    ├── _SI_:
	    └── _TZ_:
	
	Summary:
		C:\Programming\uACPI\tests\bin\table-loading-4.aml: PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR table-loading-4.aml:LoadTable scoping rules are correct:
```

## table-loading-5.aml

```
STDOUT FOR table-loading-5.aml:Load/LoadTable handle bogus-sized tables correctly:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\table-loading-5.aml"... Failed (ParseFail(LibUnimplemented))
	Namespace: 
	    \:
	    ├── MAIN: Method
	    ├── OK__: Integer(0)
	    ├── SSDT: Buffer([53, 53, 44, 54, 11, 0, 0, 0, 1, 89, 75, 54, 45, 53, 54, 0, 42, 41, 44, 54, 42, 4c, 0, 0, f0, f0, f0, f0, 49, 4e, 54, 4c, 28, 6, 23, 20, 70, d, 3f, 0, 5b, 31])
	    ├── TYPE: Integer(0)
	    ├── _GL_: Mutex
	    ├── _OSI: NativeMethod
	    ├── _OS_: String("Microsoft Windows NT")
	    ├── _REV: Integer(2)
	    ├── _GPE:
	    ├── _PR_:
	    ├── _SB_:
	    ├── _SI_:
	    └── _TZ_:
	
	Summary:
		C:\Programming\uACPI\tests\bin\table-loading-5.aml: PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR table-loading-5.aml:Load/LoadTable handle bogus-sized tables correctly:
```

## table-loading-3.aml

```
STDOUT FOR table-loading-3.aml:Recursive table loads with LoadTable:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\table-loading-3.aml"... Failed (ParseFail(LibUnimplemented))
	Namespace: 
	    \:
	    ├── ITEM: Integer(123)
	    ├── MAIN: Method
	    ├── NUMA: Integer(0)
	    ├── NUMB: Integer(0)
	    ├── PARA: Integer(0)
	    ├── PASS: String("FAIL")
	    ├── VISI: Integer(0)
	    ├── _GL_: Mutex
	    ├── _OSI: NativeMethod
	    ├── _OS_: String("Microsoft Windows NT")
	    ├── _REV: Integer(2)
	    ├── _GPE:
	    ├── _PR_:
	    ├── _SB_:
	    ├── _SI_:
	    └── _TZ_:
	
	Summary:
		C:\Programming\uACPI\tests\bin\table-loading-3.aml: PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR table-loading-3.aml:Recursive table loads with LoadTable:
```

## 2080-buffer-writes - generated

```
STDOUT FOR 2080-buffer-writes.aml:(generated) Writes to buffer fields:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\2080-buffer-writes.aml"... Failed (ParseFail(ObjectNotOfExpectedType { expected: Integer, got: Buffer }))
	Namespace: 
	    \:
	    ├── BUFF: Buffer([ac, 12, 42, ca, de, ff, cb, dd])
	    ├── BUFX: Buffer([0, 0, 0, 0, 0, 0, 0, 0])
	    ├── FAIL: Integer(0)
	    ├── FDBG: Method
	    ├── FT0_: Method
	    │   └── FI01: BufferField { offset: 0, length: 1 }
	    ├── FT10: Method
	    ├── FT11: Method
	    ├── FT12: Method
	    ├── FT13: Method
	    ├── FT14: Method
	    ├── FT15: Method
	    ├── FT16: Method
	    ├── FT17: Method
	    ├── FT18: Method
	    ├── FT19: Method
	    ├── FT1_: Method
	    ├── FT20: Method
	    ├── FT21: Method
	    ├── FT22: Method
	    ├── FT23: Method
	    ├── FT24: Method
	    ├── FT25: Method
	    ├── FT26: Method
	    ├── FT27: Method
	    ├── FT28: Method
	    ├── FT29: Method
	    ├── FT2_: Method
	    ├── FT30: Method
	    ├── FT31: Method
	    ├── FT32: Method
	    ├── FT33: Method
	    ├── FT34: Method
	    ├── FT35: Method
	    ├── FT36: Method
	    ├── FT37: Method
	    ├── FT38: Method
	    ├── FT39: Method
	    ├── FT3_: Method
	    ├── FT40: Method
	    ├── FT41: Method
	    ├── FT42: Method
	    ├── FT43: Method
	    ├── FT44: Method
	    ├── FT45: Method
	    ├── FT46: Method
	    ├── FT47: Method
	    ├── FT48: Method
	    ├── FT49: Method
	    ├── FT4_: Method
	    ├── FT50: Method
	    ├── FT51: Method
	    ├── FT52: Method
	    ├── FT53: Method
	    ├── FT54: Method
	    ├── FT55: Method
	    ├── FT56: Method
	    ├── FT57: Method
	    ├── FT58: Method
	    ├── FT59: Method
	    ├── FT5_: Method
	    ├── FT60: Method
	    ├── FT61: Method
	    ├── FT62: Method
	    ├── FT63: Method
	    ├── FT6_: Method
	    ├── FT7_: Method
	    ├── FT8_: Method
	    ├── FT9_: Method
	    ├── MAIN: Method
	    ├── PASS: Integer(0)
	    ├── _GL_: Mutex
	    ├── _OSI: NativeMethod
	    ├── _OS_: String("Microsoft Windows NT")
	    ├── _REV: Integer(2)
	    ├── _GPE:
	    ├── _PR_:
	    ├── _SB_:
	    ├── _SI_:
	    └── _TZ_:
	
	Summary:
		C:\Programming\uACPI\tests\bin\2080-buffer-writes.aml: PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR 2080-buffer-writes.aml:(generated) Writes to buffer fields:
```

## 2080-buffer-reads.aml (generated)

```
STDOUT FOR 2080-buffer-reads.aml:(generated) Reads from buffer fields:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\2080-buffer-reads.aml"... Failed (ParseFail(ObjectNotOfExpectedType { expected: Integer, got: Buffer }))
	Namespace: 
	    \:
	    ├── BUFF: Buffer([ac, 12, 42, ca, de, ff, cb, dd])
	    ├── BUFX: Buffer([0, 0, 0, 0, 0, 0, 0, 0])
	    ├── FAIL: Integer(0)
	    ├── FDBG: Method
	    ├── FT0_: Method
	    │   └── FI01: BufferField { offset: 0, length: 1 }
	    ├── FT10: Method
	    ├── FT11: Method
	    ├── FT12: Method
	    ├── FT13: Method
	    ├── FT14: Method
	    ├── FT15: Method
	    ├── FT16: Method
	    ├── FT17: Method
	    ├── FT18: Method
	    ├── FT19: Method
	    ├── FT1_: Method
	    ├── FT20: Method
	    ├── FT21: Method
	    ├── FT22: Method
	    ├── FT23: Method
	    ├── FT24: Method
	    ├── FT25: Method
	    ├── FT26: Method
	    ├── FT27: Method
	    ├── FT28: Method
	    ├── FT29: Method
	    ├── FT2_: Method
	    ├── FT30: Method
	    ├── FT31: Method
	    ├── FT32: Method
	    ├── FT33: Method
	    ├── FT34: Method
	    ├── FT35: Method
	    ├── FT36: Method
	    ├── FT37: Method
	    ├── FT38: Method
	    ├── FT39: Method
	    ├── FT3_: Method
	    ├── FT40: Method
	    ├── FT41: Method
	    ├── FT42: Method
	    ├── FT43: Method
	    ├── FT44: Method
	    ├── FT45: Method
	    ├── FT46: Method
	    ├── FT47: Method
	    ├── FT48: Method
	    ├── FT49: Method
	    ├── FT4_: Method
	    ├── FT50: Method
	    ├── FT51: Method
	    ├── FT52: Method
	    ├── FT53: Method
	    ├── FT54: Method
	    ├── FT55: Method
	    ├── FT56: Method
	    ├── FT57: Method
	    ├── FT58: Method
	    ├── FT59: Method
	    ├── FT5_: Method
	    ├── FT60: Method
	    ├── FT61: Method
	    ├── FT62: Method
	    ├── FT63: Method
	    ├── FT6_: Method
	    ├── FT7_: Method
	    ├── FT8_: Method
	    ├── FT9_: Method
	    ├── MAIN: Method
	    ├── PASS: Integer(0)
	    ├── _GL_: Mutex
	    ├── _OSI: NativeMethod
	    ├── _OS_: String("Microsoft Windows NT")
	    ├── _REV: Integer(2)
	    ├── _GPE:
	    ├── _PR_:
	    ├── _SB_:
	    ├── _SI_:
	    └── _TZ_:
	
	Summary:
		C:\Programming\uACPI\tests\bin\2080-buffer-reads.aml: PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR 2080-buffer-reads.aml:(generated) Reads from buffer fields:
```

## to-integer.aml

```
STDOUT FOR to-integer.aml:ToInteger produces correct results:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\to-integer.aml"... Failed (ParseFail(InvalidOperationOnObject { op: ToInteger, typ: String }))
	Namespace: 
	    \:
	    ├── CHEK: Method
	    ├── FCNT: Integer(0)
	    ├── MAIN: Method
	    ├── _GL_: Mutex
	    ├── _OSI: NativeMethod
	    ├── _OS_: String("Microsoft Windows NT")
	    ├── _REV: Integer(2)
	    ├── _GPE:
	    ├── _PR_:
	    ├── _SB_:
	    ├── _SI_:
	    └── _TZ_:
	
	Summary:
		C:\Programming\uACPI\tests\bin\to-integer.aml     : PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR to-integer.aml:ToInteger produces correct results:
```

## unresolved-paths.aml

```
STDOUT FOR unresolved-paths.aml:Unresolved paths don't error out when needed:
	
	Intel ACPI Component Architecture
	ASL+ Optimizing Compiler/Disassembler version 20251212
	Copyright (c) 2000 - 2025 Intel Corporation
	
	Testing AML file: "C:\\Programming\\uACPI\\tests\\bin\\unresolved-paths.aml"... Failed (ParseFail(LevelDoesNotExist(AmlName([Root, Segment("MAIN"), Segment("ANOT")]))))
	Namespace: 
	    \:
	    ├── MAIN: Method
	    ├── _GL_: Mutex
	    ├── _OSI: NativeMethod
	    ├── _OS_: String("Microsoft Windows NT")
	    ├── _REV: Integer(2)
	    ├── _GPE:
	    ├── _PR_:
	    ├── _SB_:
	    ├── _SI_:
	    └── _TZ_:
	
	Summary:
		C:\Programming\uACPI\tests\bin\unresolved-paths.aml: PARSE FAIL
	
	Test results: 0 passed, 1 failed
	
STDERR FOR unresolved-paths.aml:Unresolved paths don't error out when needed:
```
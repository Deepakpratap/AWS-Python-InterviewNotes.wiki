# Welcome to the AWS-Python-InterviewNotes wiki!
**Q. Create a prefix using boto3 and unittest case using pytest**

Response 👍 Here is an example of how to create a prefix (i.e., a folder) in Amazon S3 using the boto3 library in Python and unit test it using the pytest library:

```
import boto3
import pytest

s3 = boto3.client('s3')

def create_prefix(bucket_name, prefix_name):
    s3.put_object(Bucket=bucket_name, Key=prefix_name + '/')

def test_create_prefix(bucket_name, prefix_name):
    create_prefix(bucket_name, prefix_name)
    response = s3.list_objects(Bucket=bucket_name, Prefix=prefix_name + '/')
    assert 'Contents' in response

```

This code uses the boto3 library to create a client for the S3 service and the pytest library to write a unit test for the create_prefix function. The function create_prefix takes two arguments, the bucket_name and the prefix_name, and creates a prefix by putting an empty object with a key that has the desired prefix name and a forward slash (/) at the end. The test function test_create_prefix tests the create_prefix function by creating a prefix, listing the objects in the bucket with the given prefix, and asserting that the response contains a Contents key, indicating that there are objects in the bucket with the specified prefix.

You can run the test using the following command:

`pytest test_create_prefix.py`

**Q.write a script using python boto3 to check if bucket exists in AWS and test case using pytest**

Ans: Here's a script that uses boto3 in Python to check if a bucket exists in Amazon Web Services (AWS) S3, and includes a unit test using the pytest library:

```
import boto3
import pytest

s3 = boto3.client("s3")

def check_bucket_exists(bucket_name):
    try:
        s3.head_bucket(Bucket=bucket_name)
        return True
    except:
        return False

def test_check_bucket_exists():
    # Test if a nonexistent bucket returns False
    nonexistent_bucket = "this-bucket-does-not-exist"
    assert check_bucket_exists(nonexistent_bucket) == False

    # Test if an existing bucket returns True
    existing_bucket = "my-existing-bucket"
    s3.create_bucket(Bucket=existing_bucket)
    assert check_bucket_exists(existing_bucket) == True
    s3.delete_bucket(Bucket=existing_bucket)

if __name__ == "__main__":
    pytest.main()

```

This script creates an s3 client using boto3, then defines a function check_bucket_exists that takes a bucket_name as an argument and returns True if the bucket exists and False otherwise. It does this by sending a HEAD request to the bucket using s3.head_bucket, and catching the exception that's raised if the bucket doesn't exist. The script also includes a test function test_check_bucket_exists that tests the check_bucket_exists function. The test function creates a nonexistent bucket and an existing bucket, then checks that check_bucket_exists returns the expected values for each bucket. Finally, the script uses pytest.main to run the test.

You can run the test using the following command:
`python script.py`

**Q. How to copy files from AWS s3 one bucket to another using boto3 library and write test cases using pytest ?**
Ans: Here's a script that uses the boto3 library in Python to copy files from one bucket to another in Amazon Web Services (AWS) S3, and includes unit tests using the pytest library:

```
import boto3
import pytest

s3 = boto3.client("s3")

def copy_files(src_bucket, src_keys, dst_bucket):
    for key in src_keys:
        copy_source = {"Bucket": src_bucket, "Key": key}
        s3.copy_object(Bucket=dst_bucket, CopySource=copy_source, Key=key)

def test_copy_files():
    # Test copying files from one bucket to another
    src_bucket = "my-src-bucket"
    dst_bucket = "my-dst-bucket"
    s3.create_bucket(Bucket=src_bucket)
    s3.create_bucket(Bucket=dst_bucket)
    src_keys = ["file1.txt", "file2.txt"]
    for key in src_keys:
        s3.put_object(Bucket=src_bucket, Key=key, Body=b"")
    copy_files(src_bucket, src_keys, dst_bucket)
    for key in src_keys:
        obj = s3.get_object(Bucket=dst_bucket, Key=key)
        assert obj["ContentLength"] == 0
    s3.delete_bucket(Bucket=src_bucket)
    s3.delete_bucket(Bucket=dst_bucket)

if __name__ == "__main__":
    pytest.main()

```
This script creates an s3 client using boto3, then defines a function copy_files that takes a src_bucket, src_keys, and dst_bucket as arguments, and copies the files specified by src_keys from the src_bucket to the dst_bucket. The script also includes a test function test_copy_files that tests the copy_files function. The test function creates two buckets, puts some files in the source bucket, copies the files from the source bucket to the destination bucket, and checks that the copied files are present in the destination bucket. Finally, the script uses pytest.main to run the test.

You can run the test using the following command:

`python script.py`

**Q. write a script to delete all files from s3 prefix using boto3 and test cases using pytest.**

**Response**: Here's a script that uses the boto3 library in Python to delete all files from a specified prefix in an Amazon Web Services (AWS) S3 bucket, and includes unit tests using the pytest library:

```
import boto3
import pytest

s3 = boto3.client("s3")

def delete_files_from_prefix(bucket, prefix):
    paginator = s3.get_paginator("list_objects_v2")
    for page in paginator.paginate(Bucket=bucket, Prefix=prefix):
        keys = [content["Key"] for content in page.get("Contents", [])]
        if keys:
            s3.delete_objects(Bucket=bucket, Delete={"Objects": [{"Key": key} for key in keys]})

def test_delete_files_from_prefix():
    # Test deleting files from a prefix in a bucket
    bucket = "my-bucket"
    prefix = "files/"
    s3.create_bucket(Bucket=bucket)
    keys = [prefix + str(i) + ".txt" for i in range(3)]
    for key in keys:
        s3.put_object(Bucket=bucket, Key=key, Body=b"")
    delete_files_from_prefix(bucket, prefix)
    result = s3.list_objects_v2(Bucket=bucket)
    assert "Contents" not in result
    s3.delete_bucket(Bucket=bucket)

if __name__ == "__main__":
    pytest.main()

```
This script creates an s3 client using boto3, then defines a function delete_files_from_prefix that takes a bucket and prefix as arguments, and deletes all the files in the bucket that have the specified prefix. The script also includes a test function test_delete_files_from_prefix that tests the delete_files_from_prefix function. The test function creates a bucket, puts some files with a specified prefix in the bucket, deletes the files from the prefix, and checks that the files are no longer present in the bucket. Finally, the script uses pytest.main to run the test.

You can run the test using the following command:
`This script creates an s3 client using boto3, then defines a function delete_files_from_prefix that takes a bucket and prefix as arguments, and deletes all the files in the bucket that have the specified prefix. The script also includes a test function test_delete_files_from_prefix that tests the delete_files_from_prefix function. The test function creates a bucket, puts some files with a specified prefix in the bucket, deletes the files from the prefix, and checks that the files are no longer present in the bucket. Finally, the script uses pytest.main to run the test.

You can run the test using the following command:

`python script.py`


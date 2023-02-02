# Welcome to the AWS-Python-InterviewNotes wiki!
Q. Create a prefix using boto3 and unittest case using pytest

Response 👍 Here is an example of how to create a prefix (i.e., a folder) in Amazon S3 using the boto3 library in Python and unit test it using the pytest library:

`import boto3`
`import pytest`

`s3 = boto3.client('s3')`

`def create_prefix(bucket_name, prefix_name):`
    `s3.put_object(Bucket=bucket_name, Key=prefix_name + '/')`

`def test_create_prefix(bucket_name, prefix_name):`
    `create_prefix(bucket_name, prefix_name)`
    `response = s3.list_objects(Bucket=bucket_name, Prefix=prefix_name + '/')`
    `assert 'Contents' in response`

This code uses the boto3 library to create a client for the S3 service and the pytest library to write a unit test for the create_prefix function. The function create_prefix takes two arguments, the bucket_name and the prefix_name, and creates a prefix by putting an empty object with a key that has the desired prefix name and a forward slash (/) at the end. The test function test_create_prefix tests the create_prefix function by creating a prefix, listing the objects in the bucket with the given prefix, and asserting that the response contains a Contents key, indicating that there are objects in the bucket with the specified prefix.

You can run the test using the following command:

`pytest test_create_prefix.py`









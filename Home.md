## S3 Deployment

Go to the AWS console and go to the S3 console. From here, we create a new bucket.
<img width="1999" height="1125" alt="image23" src="https://github.com/user-attachments/assets/77712f47-64b1-4441-bb5d-d60fc24aeefd" />
<img width="1999" height="1125" alt="image13" src="https://github.com/user-attachments/assets/62002db9-a38f-4054-9390-c68919ad5953" />
<img width="1999" height="1125" alt="image15" src="https://github.com/user-attachments/assets/b1a496a9-81ff-4a51-967a-b4f2495d0982" />

We give the bucket a unique name. Turn off "Block all public access". Then we create the bucket at the bottom.
<img width="1999" height="1125" alt="image14" src="https://github.com/user-attachments/assets/8ccfa701-3e56-47e4-984e-5d731089d4e2" />
<img width="1999" height="1125" alt="image5" src="https://github.com/user-attachments/assets/b8c0a598-4a86-4f5f-9337-ccd9b2072114" />
<img width="1999" height="1125" alt="image6" src="https://github.com/user-attachments/assets/c67235f9-22ce-4b22-9740-8f6bbad1f00e" />

This bucket should now show up in your list of buckets. Click on it and then choose to upload to the bucket. 
<img width="1999" height="1125" alt="image3" src="https://github.com/user-attachments/assets/1048f0f6-243a-4c7b-9e3e-8808c8629c7b" />
<img width="1999" height="1125" alt="image20" src="https://github.com/user-attachments/assets/949040f1-88f5-47f5-8c2c-87d1506e6f4d" />

Then, we press add folder and upload the source folder of our entire website (all of part 1) into the bucket. Then, we press upload and press close in the top right once the upload is finished.
<img width="1999" height="1125" alt="image12" src="https://github.com/user-attachments/assets/cbd21c8c-660b-4f1a-b1de-a4f31c2823df" />
<img width="1999" height="1125" alt="image11" src="https://github.com/user-attachments/assets/2f5ae22f-4e23-4dd1-a2a1-e0a307601edb" />
<img width="1999" height="1125" alt="image1" src="https://github.com/user-attachments/assets/607a1321-9a3a-4c4b-a8e3-8d15e4623878" />

Then, we go into the properties of the S3 bucket, scroll down, and enable static website hosting.
<img width="1999" height="1124" alt="image17" src="https://github.com/user-attachments/assets/c5465093-7c6c-41e5-abea-bd013f89c261" />
<img width="1999" height="1125" alt="image10" src="https://github.com/user-attachments/assets/8650e2ec-ed1e-4621-9d1e-cce1d332a212" />
<img width="1999" height="1121" alt="image2" src="https://github.com/user-attachments/assets/aea863a1-52ab-49ef-b94a-80c465547d24" />

Next, we go to the permissions tab, press edit, and add this policy:
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowPublicAccesstoObjects",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "YOUR-BUCKET-ARN/*"
        }

    ]
}
```

YOUR-BUCKET-ARN should be replaced with ARN which is given on the edit bucket policy screen. This policy makes it so that anyone is able to make a get request to our bucket and access the website.
<img width="1999" height="1125" alt="image7" src="https://github.com/user-attachments/assets/ae12a467-5d8b-472d-9abe-46df9bb00212" />
<img width="1999" height="1125" alt="image19" src="https://github.com/user-attachments/assets/5f62367e-41f7-4199-97db-4ed6c5ecc0a8" />
<img width="1999" height="1125" alt="image8" src="https://github.com/user-attachments/assets/5fb0e300-3b2a-452f-abf4-7df91192e6ab" />
<img width="1999" height="1125" alt="image18" src="https://github.com/user-attachments/assets/131e4e44-cadd-4091-9df8-a082a12d3e51" />

Then, we go back to properties, go to static web hosting, and then click the Bucket website endpoint given there in order to access the website.
<img width="1999" height="1125" alt="image16" src="https://github.com/user-attachments/assets/9159a5c2-d8bb-453d-b129-5eae6a1b4b10" />
<img width="1999" height="1125" alt="image21" src="https://github.com/user-attachments/assets/3f7dea8e-764d-423c-9d01-7eceafdd6207" />
<img width="1999" height="1125" alt="image9" src="https://github.com/user-attachments/assets/2f1d8186-f45f-498f-ad7b-0c59f7703f31" />

Our final URL is:
http://cs651-group-3-project-1-part-3-automated-ice-truck.s3-website-us-east-1.amazonaws.com/

## Costs
Since this is hosted in an S3 bucket, we have to pay the storage cost. For an S3 standard, the first 50 TB/ Month is $0.023 per GB. Since our static website content is small, we will not have to pay very much to keep the S3 bucket up. Since this is a website, it will also have to service GET requests to deliver content. For S3 Standard, this is $0.0004 per 1000 GET requests. This means we can service a lot of people at a cheap cost. This data is found at https://aws.amazon.com/s3/pricing/. 
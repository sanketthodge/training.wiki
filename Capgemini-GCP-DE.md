# Lab 1: Cloud Storage

export BUCKET_NAME=sanket-capgemini

echo $BUCKET_NAME

gsutil ls gs://$BUCKET_NAME

gsutil cp a.txt gs://$BUCKET_NAME

gsutil acl get gs://$BUCKET_NAME/a.txt 

gsutil acl set private gs://$BUCKET_NAME/a.txt

gsutil acl get gs://$BUCKET_NAME/a.txt

gsutil acl ch -u AllUsers:R gs://$BUCKET_NAME/a.txt

gsutil acl get gs://$BUCKET_NAME/a.txt

gsutil lifecycle get gs://$BUCKET_NAME

nano life.json

{
    "rule":
    [
        {
                "action": {"type": "Delete"},
                "condition": {"age": 31}
        }
    ]
}

gsutil lifecycle set life.json gs://$BUCKET_NAME

gsutil lifecycle get gs://$BUCKET_NAME

gsutil versioning get gs://$BUCKET_NAME

gsutil versioning set on gs://$BUCKET_NAME

gsutil versioning get gs://$BUCKET_NAME

gcloud storage cp -v a.txt gs://$BUCKET_NAME

gcloud storage ls -a gs://$BUCKET_NAME/a.txt

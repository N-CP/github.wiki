## Installation of Amazon Inspector Agent on AWS EC2 instance 

Amazon Inspector enables you to analyze the behavior of your AWS resources and helps you to identify potential security issues. Using Amazon Inspector, you can define a collection of AWS resources that you want to include in an assessment target. You can then create an assessment template and launch a security assessment run of this target.

### **Installation Steps**

### Step-1:-Sign in to your EC2 instance running a Linux-based operating system where you want to install the Amazon Inspector Agent

### Step-2:-Download the agent installation script by running one of the following commands

        $wget https://d1wk0tztpsntt1.cloudfront.net/linux/latest/install

<kbd>![13](https://github.com/N-CP/github/blob/master/13.JPG)</kbd>

        $curl -O https://d1wk0tztpsntt1.cloudfront.net/linux/latest/install

<kbd>![14](https://github.com/N-CP/github/blob/master/14.JPG)</kbd>

### Step-3:-Verify that the Amazon Inspector Agent installation script is not altered or corrupted.

* Install the GPG Tools

        $ yum install gnupg

<kbd>![9](https://github.com/N-CP/github/blob/master/9.JPG)</kbd>

* Authenticate and Import the Public Key

   1. Copy the key from the following text and paste it into a file called inspector.key. Be sure to include everything 
      that follows

            -----BEGIN PGP PUBLIC KEY BLOCK-----
            Version: GnuPG v2.0.18 (GNU/Linux)

            mQINBFYDlfEBEADFpfNt/mdCtsmfDoga+PfHY9bdXAD68yhp2m9NyH3BOzle/MXI
            8siNfoRgzDwuWnIaezHwwLWkDw2paRxp1NMQ9qRe8Phq0ewheLrQu95dwDgMcw90
            gf9m1iKVHjdVQ9qNHlB2OFknPDxMDRHcrmlJYDKYCX3+MODEHnlK25tIH2KWezXP
            FPSU+TkwjLRzSMYH1L8IwjFUIIi78jQS9a31R/cOl4zuC5fOVghYlSomLI8irfoD
            JSa3csVRujSmOAf9o3beiMR/kNDMpgDOxgiQTu/Kh39cl6o8AKe+QKK48kqO7hra
            h1dpzLbfeZEVU6dWMZtlUksG/zKxuzD6d8vXYH7Z+x09POPFALQCQQMC3WisIKgj
            zJEFhXMCCQ3NLC3CeyMq3vP7MbVRBYE7t3d2uDREkZBgIf+mbUYfYPhrzy0qT9Tr
            PgwcnUvDZuazxuuPzucZGOJ5kbptat3DcUpstjdkMGAId3JawBbps77qRZdA+swr
            o9o3jbowgmf0y5ZS6KwvZnC6XyTAkXy2io7mSrAIRECrANrzYzfp5v7uD7w8Dk0X
            1OrfOm1VufMzAyTu0YQGBWaQKzSB8tCkvFw54PrRuUTcV826XU7SIJNzmNQo58uL
            bKyLVBSCVabfs0lkECIesq8PT9xMYfQJ421uATHyYUnFTU2TYrCQEab7oQARAQAB
            tCdBbWF6b24gSW5zcGVjdG9yIDxpbnNwZWN0b3JAYW1hem9uLmNvbT6JAjgEEwEC
            ACIFAlYDlfECGwMGCwkIBwMCBhUIAgkKCwQWAgMBAh4BAheAAAoJECR0CWBYNgQY
            8yUP/2GpIl40f3mKBUiSTe0XQLvwiBCHmY+V9fOuKqDTinxssjEMCnz0vsKeCZF/
            L35pwNa/oW0OJa8D7sCkKG+8LuyMpcPDyqptLrYPprUWtz2+qLCHgpWsrku7ateF
            x4hWS0jUVeHPaBzI9V1NTHsCx9+nbpWQ5Fk+7VJI8hbMDY7NQx6fcse8WTlP/0r/
            HIkKzzqQQaaOf5t9zc5DKwi+dFmJbRUyaq22xs8C81UODjHunhjHdZ21cnsgk91S
            fviuaum9aR4/uVIYOTVWnjC5J3+VlczyUt5FaYrrQ5ov0dM+biTUXwve3X8Q85Nu
            DPnO/+zxb7Jz3QCHXnuTbxZTjvvl60Oi8//uRTnPXjz4wZLwQfibgHmk1++hzND7
            wOYA02Js6v5FZQlLQAod7q2wuA1pq4MroLXzziDfy/9ea8B+tzyxlmNVRpVZY4Ll
            DOHyqGQhpkyV3drjjNZlEofwbfu7m6ODwsgMl5ynzhKklJzwPJFfB3mMc7qLi+qX
            MJtEX8KJ/iVUQStHHAG7daL1bxpWSI3BRuaHsWbBGQ/mcHBgUUOQJyEp5LAdg9Fs
            VP55gWtF7pIqifiqlcfgG0Ov+A3NmVbmiGKSZvfrc5KsF/k43rCGqDx1RV6gZvyI
            LfO9+3sEIlNrsMib0KRLDeBt3EuDsaBZgOkqjDhgJUesqiCy
            =iEhB
            -----END PGP PUBLIC KEY BLOCK-----

* At a command prompt in the directory where you saved inspector.key, use the following command to import the Amazon Inspector public key into your keyring

        $gpg --import inspector.key

<kbd>![10](https://github.com/N-CP/github/blob/master/10.JPG)</kbd>

* Make a note of the key value; you need it in the next step. In the preceding example, the key value is 58360418.

* Verify the fingerprint by running the following command, replacing key-value with the value from the preceding step:
     
        $gpg --fingerprint key-value

<kbd>![11](https://github.com/N-CP/github/blob/master/11.JPG)</kbd>

* Verify the Signature of the Package.To verify the Amazon Inspector installation script signature

1. At a command prompt, run the following command to download the signature file for the installation script

        $curl -O https://d1wk0tztpsntt1.cloudfront.net/linux/latest/install.sig

2. Verify the signature by running the following command at a command prompt in the directory where you saved install.sig 
   and the Amazon Inspector installation file. Both files must be present

        $gpg --verify ./install.sig

<kbd>![12](https://github.com/N-CP/github/blob/master/12.JPG)</kbd>

If the output contains the phrase Good signature from "Amazon Inspector <inspector@amazon.com>", it means that the signature has successfully been verified, and you can proceed to run the Amazon Inspector installation script.

### Step-4:-To install the agent, run 

        $sudo bash install.

<kbd>![7](https://github.com/N-CP/github/blob/master/7.JPG)</kbd>

### Step-5:-To verify that the Amazon Inspector Agent is running

        $sudo /opt/aws/awsagent/bin/awsagent status

### Step-6:-To start/stop the Amazon Inspector Agent run following commands
 
        $sudo /etc/init.d/awsagent start

        $sudo /etc/init.d/awsagent stop

<kbd>![8](https://github.com/N-CP/github/blob/master/8.JPG)</kbd>


### Reference Links:

https://docs.aws.amazon.com/inspector/latest/userguide/inspector_installing-uninstalling-agents.html

https://docs.aws.amazon.com/inspector/latest/userguide/inspector_verify-sig-agent-download-linux.html


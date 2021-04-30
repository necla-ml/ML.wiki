General practices follow the 12 Factor App.

## [12 Factor App](https://12factor.net/)

### III. Config

#### Prep.

1. AWS credentials from admin
2. For development machines, store credentials in `~/.aws` that no others can access
3. For EC2/IoT/DeepLens, assign roles to access KMS and S3 to begin with
4. Create [Customer Master Key](https://docs.aws.amazon.com/kms/latest/developerguide/create-keys.html)

#### Practices

1. Populate secrets as `.env`
    - login credentials
      - git/https: user/passwd
      - git/ssh: .pem key
    - API keys
    - Tokens
2. Encrypt with CMK and upload to S3
3. Grant users and EC2/IoT instances access to S3
4. Users and EC2/IoT instances acquires key to decrypt secretes from S3 and export to the runtime environment
5. The program acquires secrets from the environment variables

#### References

- [Handling Environment Secrets in Docker on the AWS Container Service](http://bit.ly/38lRp1Z)
- [Secrets: write-up best practices, do's and don'ts, roadmap](https://github.com/moby/moby/issues/13490)

## Coding Style

- PyTorch source code and documentation
- [Black](https://github.com/python/black) code formatter for Python

## Coding Guidelines

### Required

- modular
  * PyTorch package organization
- multi-GPU and checkpointing

### Professional

- workflow
  * [ignite](https://github.com/pytorch/ignite)
  * [torchnet](https://github.com/pytorch/tnt)
- progress visualization
  * [Visdom](http://bit.ly/2HrAm4k)
  * [Tensorboard](http://bit.ly/2HrzD31)
- mixed precision
  * [PyTorch Pretrained BERT](https://github.com/huggingface/pytorch-pretrained-BERT)

## Version Control

- GitLab and [Git](Git)
- Git LFS for binaries if not shared
- `/zdata` for shared data

## Package Management

Use `conda` as the default package dependency manager whenever possible to avoid unexpected complexities with `pip`.
The convention is maintain at least the two distributions for ease of development and testing:
- `make conda-build`: build the distribution for end users to install in the system path
  - `pip install --no-deps --ignore-installed --no-use-wheel -vv .`
- `make dev-setup`: local `pip` installation for modifications in place
  - `pip install --no-deps --ignore-installed --no-use-wheel -vv -e .`

### Minimal conda packages ### 

- [Miniconda](https://docs.conda.io/en/latest/miniconda.html)
  - [packaging](https://python-packaging-tutorial.readthedocs.io/en/latest/conda.html)
  - [meta.yaml](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html)
  - [build env](https://docs.conda.io/projects/conda-build/en/latest/user-guide/environment-variables.html)

## Cluster over Slurm

- [Setup](Setup)
- [Slurm](Slurm)

## Agile Development Process

- [GitLab Agile Planning](http://bit.ly/2qCqoqT)
- [GitLab for Agile Development](http://bit.ly/2K8Dx1G)

## Continuous Integration and Delivery

- [Continuous Delivery for Machine Learning](https://martinfowler.com/articles/cd4ml.html)
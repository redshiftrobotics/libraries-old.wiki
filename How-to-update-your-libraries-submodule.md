This page will show you how to update your libraries submodule to a newer version of the SAAS libraries. This assumes that you already have a submodule set up, as demonstrated in [Adding the SAAS libraries to your repository][1].

Updating your submodule is surprisingly easy. The process uses the Git shell and consists of pulling new changes into the libraries, then committing the result.

## Steps

Here's the step-by-step:

1. Open your repository in GitHub for Windows<sup>1</sup>. In the upper-right hand corner, click the gear icon, then click "Open in Git Shell".
2. Execute `cd $target`, where `$target` is the name of the directory that your submodule is in.
3. Pull the changes as you would in a normal Git repository. If you don't know what this means, execute `git pull`.
4. Change back into the main repository by executing `cd ..`
5. Commit the results, making sure that `$target` is checked (GitHub for Windows) or that `$target` is in the staging area<sup>2</sup> (`git commit`).

## Footnotes

<sup>1</sup>: You don't have to use GitHub for Windows; all you need is a shell than can access `git`. GitHub for Windows is used here for simplicity.

<sup>2</sup>: By executing `git add $target`.

 [1]: https://github.com/saasrobotics/Libraries/wiki/Adding-the-SAAS-libraries-to-your-repository

This page will show you how to update your libraries submodule to a newer version of the SAAS libraries. This assumes that you already have a submodule set up, as demonstrated in [Adding the SAAS libraries to your repository][1].

Updating your submodule is surprisingly easy. The process uses the Git shell and consists of pulling new changes into the libraries, then committing the result.

## Consider not doing this

Unless there is a very specific reason that you want to update the libraries, you probably shouldn't be doing this - especially if you are not a Git expert. This is because even though these libraries are largely backwards-compatible, it's still better to stay where you are and not risk breaking something. Keep in mind that not only could your code potentially break due to library changes, you could somehow botch the upgrade and be left with a submodule that was broken somehow. This is unlikely to happen, but you might as well play it safe.

If you're at SAAS, you may want consult either Isaac or AJ (the maintainers of the libraries) as to whether or not you should upgrade. They will be able to evaluate your specific situation, provide advice, and help you perform the upgrade.

See also our [versioning policy][2].

## Steps

If you still want to update your submodule, here's the step-by-step:

1. Open your repository in GitHub for Windows<sup>1</sup>. In the upper-right hand corner, click the gear icon, then click "Open in Git Shell".
2. Execute `cd $target`, where `$target` is the name of the directory that your submodule is in.
3. Pull the changes as you would in a normal Git repository. If you don't know what this means, execute `git pull`.
4. Change back into the main repository by executing `cd ..`
5. Commit the results, making sure that `$target` is checked (GitHub for Windows) or that `$target` is in the staging area<sup>2</sup> (`git commit`).

## Footnotes

<sup>1</sup>: You don't have to use GitHub for Windows; all you need is a shell than can access `git`. GitHub for Windows is used here for simplicity.

<sup>2</sup>: By executing `git add $target`.

 [1]: https://github.com/saasrobotics/Libraries/wiki/Adding-the-SAAS-libraries-to-your-repository
 [2]: https://github.com/saasrobotics/Libraries/wiki/Versioning-policy

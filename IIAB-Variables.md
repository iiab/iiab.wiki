# _**[THIS DOC'S CURRENTLY BEING REWRITTEN IN 2023! SUGGESTIONS APPRECIATED!]**_

# Internet-in-a-Box (IIAB) Variables

## Configuration Variables

[Internet-in-a-Box](https://internet-in-a-box.org) (IIAB) uses [Ansible](https://wiki.iiab.io/go/FAQ#What_is_Ansible_and_what_version_should_I_use%3F) playbooks to install IIAB software and any IIAB apps you choose.  A sequence of operations and a set of conventions define variables of differing scope[*] to organize your IIAB installation(s).

[*] Though most IIAB/Ansible variables are global variables, as a practical matter.

## Facts

When [Ansible](https://github.com/iiab/iiab/wiki/Technical-Contributors-Guide#female_detective-understanding-ansible) starts it gathers a long list of ['facts'](https://docs.ansible.com/ansible/latest/user_guide/playbooks_vars_facts.html) about the host on which installation will take place.  It also permits a [local_facts script](https://github.com/iiab/iiab/blob/master/scripts/local_facts.fact) to gather any additional facts, helpful to installing IIAB and IIAB apps.

Ansible explores hardware and OS, setting a [large number of variables](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_vars_facts.html#ansible-facts) with prefix `ansible_` (aside: Ansible's [special, magic and connection variables](https://docs.ansible.com/ansible/latest/reference_appendices/special_variables.html) are similar).

## Variable Files

Two var files are most important:

- [/opt/iiab/iiab/vars/default_vars.yml](https://github.com/iiab/iiab/blob/master/vars/default_vars.yml) holds default values for a large number of global IIAB variables, that help with installation.
- [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F) allows IIAB implementers to override default_vars.yml, and set any other vars that might be necessary.  <!-- These parameters are either ones that a deployment may wish to override, such as iiab_domain, or global constants. -->

Several [suggested local_vars.yml files](https://github.com/iiab/iiab/tree/master/vars) are available to choose from, to help you get oriented.  IIAB's [1-line installer](https://download.iiab.io) will even help you copy one of these to [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F) whereupon you're invited to customize and edit .

Changes should NOT be made to default_vars.yml (changes will be overwritten during any subsequent pull from the Git repository).

<!--
Variables Set in the Admin Console
==================================

When installation is carried out using the [Admin Console](https://github.com/iiab/iiab-admin-console#admin-console-documentation) an additional variable file is populated, /etc/iiab/config_vars.yml, which is set via a graphical user interface.  Values in this file further override values in default_vars.yml and local_vars.yml files.  It should be kept in mind that the order of precedence of the variables files is that config_vars.yml overrides local_vars.yml, and local_vars.yml overrides default_vars.yml.  This is true whether the console is used to perform an install or one of the command line scripts.
-->

<!-- Computed or Derived Variables -->
## local_facts.fact

After Ansible has gathered its facts and loaded the variables files, it starts running roles in the order given in the top-level playbook.

For IIAB the first role is [0-init](https://github.com/iiab/iiab/tree/master/roles/0-init).  It runs **/etc/ansible/facts.d/local_facts.fact** [*] to establish about a dozen variables that will be broadly useful, when installing or configuring IIAB and any needed IIAB apps.

[*] Copied from [/opt/iiab/iiab/scripts/local_facts.fact](https://github.com/iiab/iiab/blob/master/scripts/local_facts.fact) to `/etc/ansible/facts.d/` by [iiab-install](https://github.com/iiab/iiab/blob/master/iiab-install).

<!-- the local_facts module and then sets any variables that are derived from any of the above in computed_vars.yml.  For this reason the prep tag needs to be included any time an install is done using tags only. -->

## Role Variables

Each [Ansible role](https://github.com/iiab/iiab/tree/master/roles) can declare variables within its defaults/main.yml.  These variables have the lowest level of precedence &mdash; essentially only taking effect when no value was set anywhere else.

Our convention is to define variables in this file to softcode parameters and to make sure the variable will not be undefined if used elsewhere.  These may be thought of as role-specific constants (and are particular useful during software development and QA!)

## Install and Enable

Almost every role <!-- except those that are dependencies of other roles, like mysql, --> has 2 global variables `<role name>_install` and `<role name>_enabled`, that specify whether the role should be installed / enabled (or disabled!)

NOTE: IIAB does NOT currently support uninstalling of roles a.k.a. apps or services.

NOTE: If an IIAB app has been successfully installed, that will be recorded within **/etc/iiab/iiab_state.yml** &mdash; do NOT manually edit that file!

## Hostname and Domain

Hostname and Domain variables default to:

* iiab_hostname: box
* iiab_domain: lan

Hostname defaults to `box` but in the past was `schoolserver` because that's what OLPC XO laptops expected.

You can change these variables in [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F) (preferably prior to installing IIAB) and also after IIAB is installed, e.g. using IIAB's Admin Console.

<!--
## Variables in YML Files

Ansible supports a set_fact command that can be used for variable assignment inside a particular yml file.  By convention these should only be local variables except for the use of this command in computed_vars.yml.
-->

## Use of Variables in Ansible Playbooks

Here are the main IIAB playbooks in [/opt/iiab/iiab](https://github.com/iiab/iiab):

<!-- * iiab.yml - used by ./runtags & ./runansible, with config_vars.yml
* iiab-base.yml - for ./install-support to install OpenVPN (idea: prior to installing IIAB) -->
* iiab-stages.yml - run by ./iiab-install (the only one that front-loads roles/0-init/defaults/main.yml, as of July 2022!)
* run-one-role.yml - run by ./runrole to manually run any role, or any one stage (0-to-9)
* iiab-network.yml - run by ./iiab-network runs [roles/network](https://github.com/iiab/iiab/tree/master/roles/network) <!-- using config_vars.yml (just runs networking play) -->
* <strike>iiab-from-console.yml - run by Admin Console’s “Install Configured Options” using config_vars.yml</strike> [No longer used as of July 2022?]
* [Admin Console might generate others on-the-fly, then throw them away]

## Settings Files in /etc/iiab

Customize this file so that [iiab-install](https://github.com/iiab/iiab/blob/master/iiab-install) (and others) correctly install IIAB and install/enable/disable your chosen IIAB apps:

* [local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F)

Please do NOT touch other files in `/etc/iiab` but feel free to take a look &mdash; here are a few examples:

* iiab.env - essential variables during installation; holds STAGE (counter) for iiab-install's 9 steps in iiab-stages.yml
* iiab.env.py, <strike>iiab.env.pyc</strike> - Python code/class to read iiab.env (basically exports WWWROOT == /library/www/html for iiab-refresh-wiki-docs, iiab-make-kiwix-lib)
* iiab.ini - tracks what’s been installed, in sequence, with dates (this state is recorded by iiab-install and [runrole](https://github.com/iiab/iiab/blob/master/runrole))
* <strike>config_vars.yml - null file must be “{}”, further populated by Admin Console’s “Save Configuration” button.  Used by iiab.yml & iiab-from-console.yml with vars/default_vars.yml & /etc/iiab/local_vars.yml</strike>
* uuid - used by OpenVPN, for future analytics "fieldback", currently not used on RPi Zero W ([#271](https://github.com/iiab/iiab/pull/271))
<!-- * openvpn_handle - human-readable machine identifier used by OpenVPN -->
* kiwix_catalog.json - downloaded from Kiwix.org when you click “Refresh Kiwix Catalog” in Admin Console

## Order of Execution and Precedence

In order of execution:

* Get [Ansible](https://github.com/iiab/iiab/wiki/Technical-Contributors-Guide#female_detective-understanding-ansible) facts including [local facts](https://github.com/iiab/iiab/blob/master/scripts/local_facts.fact)
* Load any vars particular to [roles](https://github.com/iiab/iiab/tree/master/roles)
* Load [roles/0-init/defaults/main.yml](https://github.com/iiab/iiab/blob/master/roles/0-init/defaults/main.yml) ([iiab-stages.yml](https://github.com/iiab/iiab/blob/master/iiab-stages.yml) uses this one, BUT [run-one-role.yml](https://github.com/iiab/iiab/blob/master/run-one-role.yml) and [iiab-from-console.yml](https://github.com/iiab/iiab/blob/master/iiab-from-console.yml) do not)
* Load [default_vars.yml](https://github.com/iiab/iiab/blob/master/vars/default_vars.yml)
* Load OS-dependent variables i.e. [/opt/iiab/iiab/vars](https://github.com/iiab/iiab/tree/master/vars)/{{ ansible_local.local_facts.os_ver }}.yml
* Load [local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F)
* Load **iiab_state.yml** (explained [above](#install-and-enable))
* <strike>Load config_vars.yml (might still be used by Admin Console's [iiab-cmdsrv3.py](https://github.com/iiab/iiab-admin-console/blob/master/roles/cmdsrv/files/iiab-cmdsrv3.py#L3672) around line 3672)</strike> [obsolete as of July 2022]
* <strike>Run computed_vars.yml (part of [0-init](https://github.com/iiab/iiab/tree/master/roles/0-init))</strike> [appears obsolete as of 2019?]

If you want to understand the "22 levels" of variable precedence at a deeper level, please see [Ansible's official doc](https://docs.ansible.com/ansible/latest/user_guide/playbooks_variables.html#understanding-variable-precedence).

## Related Docs

- [IIAB Architecture](https://github.com/iiab/iiab/wiki/IIAB-Architecture)
- [Technical Contributors Guide](https://github.com/iiab/iiab/wiki/Technical-Contributors-Guide)
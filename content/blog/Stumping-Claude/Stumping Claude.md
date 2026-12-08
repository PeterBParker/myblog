+++
title= "Stumping Claude"
date= "2026-12-08"
tags= ["post"]
draft= false
+++

Today I set out to see if I could stump Claude, and for a while I also ended up stumping myself. I had encountered a problem this past year when attempting to setup a shared, local Podman image store for all users. Without this, Podman stores a copy of an image per user account which adds up fast when dealing with massive (10-70 GB) images. 

I had attempted this with the assistance of local models, and really got turned around with them. I eventually solved this on my own, but months later I can't remember how I did it. *cue promo for documentation* 

What I do remember is that the local models had problems when dealing with older OS and software versions, so I decided to start there to see if the modern, cloud-hosted Anthropic models Haiku and Opus do any better.

Here is the prompt:
```
I need you to provide me a linux and podman configuration to enable the sharing of large image files (over 2 GB) across all users on a host machine. The users should not require root access for their podman client to list and pull the images in the shared store. The Linux host is running Selinux and the linux configuration should account for that. I want an Ansible script to automate this setup. I am using RHEL 9. 9.
```


Here is the cropped result showcasing the method both Haiku and Opus attempted:
```
---
- name: Shared read-only Podman image store (RHEL 9, SELinux enforcing)
  hosts: container_hosts
  become: true
...

    - name: Deploy system-wide storage.conf that exposes the shared store
      ansible.builtin.template:
        src: templates/storage.conf.j2
        dest: /etc/containers/storage.conf
        owner: root
        group: root
        mode: "0644"
        backup: true
...

    - name: Make the shared store read-only for non-root users
      ansible.builtin.file:
        path: "{{ shared_graphroot }}"
        state: directory
        recurse: true
        owner: root
        group: root
        mode: "u=rwX,go=rX"
```

I noticed that its approach was to modify the system-wide storage conf in `/etc/containers/storage.conf` and assume that the rootless user's Podman client would pick up those settings. At the time, I didn't realize it, but this will not work on RHEL 9.

After executing this and spending an hour debugging with Haiku and then escalating to Opus, I reluctantly fell back on my last resort: manually reading the raw technical documentation for the version of my installed software. Absolutely prehistoric methods, I know. In the docs for Podman 5.5, which was the version installed by Claude's Ansible playbook when executed on RHEL 9.9, I noticed an incriminating line:
```
When Podman runs in rootless mode, the file `$HOME/.config/containers/storage.conf` is used instead of the system defaults.
```
This is apparently true even if that file doesn't exist. The latest Podman docs specify that the client will first read the system default config (the etc path), but the latest Podman docs are for v6, not 5.5.

I prompt Claude to determine if there a minimum version requirement for its Ansible script to work. 

![screenshot of claude chat[stumping-claude-1]]

Disappointing, and rather revealing as to the limits of this model. I wanted it to:

- Look at the default repos installed on RHEL 9
- Determine the latest available Podman version that would have been installed via its Ansible command
- Consult the Podman docs for that version 
- Craft a solution from there.

That sort of multi-step implied reasoning seems to be a significant limitation of current AI models like Haiku and Opus.

I spent about two hours attempting to debug this issue with Haiku and then Opus to rather similar results. Neither were able to identify the issue, and only Opus offered a functional workaround. But I didn't want a workaround, I wanted to understand why what **should** be working wasn't.

This whole exercise was incredibly illuminating for me to reveal implied sequences of reasoning that software engineers acquire over time that AI struggles with. I don't say this to boo the technology and dismiss it as unusable, but rather to better increase my ability to identify tasks that I wouldn't think of as "hard" but might be problematic when leveraging AI to code. 

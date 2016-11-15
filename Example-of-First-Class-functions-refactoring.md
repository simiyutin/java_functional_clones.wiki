Assuming we have following piece of code:

    public List<Invoice> findInvoicesFromOracle(List<Invoice> invoices) {
        List<Invoice> result = new ArrayList<>();
        for(Invoice invoice: invoices) {
            if(invoice.getCustomer() == Customer.ORACLE) {
                result.add(invoice);
            }
        }
        return result;
    }

    public List<Invoice> findInvoicesFromMicrosoft(List<Invoice> invoices) {
        List<Invoice> result = new ArrayList<>();
        for(Invoice invoice: invoices) {
            if(invoice.getCustomer() == Customer.MICROSOFT) {
                result.add(invoice);
            }
        }
        return result;
    }

after built-in IDEA to-streams refactoring mechanism we obtain:

    public List<Invoice> findInvoicesFromOracle(List<Invoice> invoices) {
        List<Invoice> result = invoices.stream().filter(invoice -> invoice.getCustomer() == Customer.ORACLE).collect(Collectors.toList());
        return result;
    }

    public List<Invoice> findInvoicesFromMicrosoft(List<Invoice> invoices) {
        List<Invoice> result = invoices.stream().filter(invoice -> invoice.getCustomer() == Customer.MICROSOFT).collect(Collectors.toList());
        return result;
    }

And finally, after First-Class functions refactoring we got this:

    public List<Invoice> findInvoicesFromCompany(List<Invoice> invoices, Predicate<Invoice> predicate) {
        List<Invoice> result = invoices.stream().filter(invoice -> predicate.test(invoice)).collect(Collectors.toList());
        return result;
    }

If all possible suggested automatic refactoring are applied, result is following:

    public List<Invoice> findInvoicesFromCompany(List<Invoice> invoices, Predicate<Invoice> predicate) {
        return invoices.stream().filter(predicate::test).collect(Collectors.toList());
    }
